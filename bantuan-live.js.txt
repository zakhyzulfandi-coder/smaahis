(() => {
  "use strict";
  const $ = id => document.getElementById(id);
  const ui = Object.fromEntries(["viewerRole","senderRole","viewerPanel","senderPanel","create","offerStage","offerOut","copyOffer","answerIn","connect","offerIn","accept","answerStage","answerOut","copyAnswer","consent","share","status","indicator","video","placeholder","previewInfo","sessionCode","timer","play","stop","liveBar","quickStop"].map(id => [id,$(id)]));
  const duration = 10 * 60 * 1000;
  const iceServers = [{ urls:"stun:stun.l.google.com:19302" }];
  let role = "viewer", session = null, busy = false, generation = 0;
  function status(text, error = false) {
    ui.status.textContent = text;
    ui.status.classList.toggle("error",error);
  }
  function cameraIndicator(active) {
    ui.indicator.classList.toggle("on",active);
    ui.liveBar.hidden=!(active && role==="sender");
    document.body.classList.toggle("live-active",active && role==="sender");
    ui.indicator.textContent = active ? (role === "sender" ? "Kamera aktif" : "Video langsung") : "Kamera mati";
  }
  function randomId() {
    return Array.from(crypto.getRandomValues(new Uint8Array(16)),b=>b.toString(16).padStart(2,"0")).join("");
  }
  function encode(packet) {
    return "AHISLIVE1." + btoa(JSON.stringify(packet));
  }
  function decode(text, type) {
    text = text.trim();
    if (!text.startsWith("AHISLIVE1.") || text.length > 150000) throw new Error("Kode sesi tidak valid.");
    let packet;
    try { packet = JSON.parse(atob(text.slice(10))); } catch (_) { throw new Error("Kode sesi rusak."); }
    if (!packet || packet.v !== 1 || packet.type !== type || !/^[0-9a-f]{32}$/.test(packet.id) ||
        !Number.isSafeInteger(packet.expires) || packet.expires <= Date.now() || packet.expires > Date.now()+duration+30000 ||
        typeof packet.sdp !== "string" || packet.sdp.length > 100000) throw new Error("Kode sesi tidak valid atau sudah kedaluwarsa.");
    const media = [...packet.sdp.matchAll(/^m=(\S+)/gm)].map(m=>m[1]);
    if (media.length !== 2 || media.filter(x=>x==="video").length!==1 || media.filter(x=>x==="application").length!==1) throw new Error("Kode bukan sesi video Bantuan Live.");
    return packet;
  }
  function updateControls() {
    const active = !!session;
    ui.viewerRole.disabled = active || busy;
    ui.senderRole.disabled = active || busy;
    ui.create.disabled = active || busy;
    ui.accept.disabled = active || busy;
    ui.connect.disabled = busy || !active || role !== "viewer" || session.answerApplied;
    ui.share.disabled = busy || !active || role !== "sender" || !session.connected || !session.channel || session.channel.readyState!=="open" || !!session.stream || !ui.consent.checked || document.hidden;
    ui.stop.disabled = !active && !busy;
  }
  function setRole(next) {
    if (session || busy) return;
    role=next;
    ui.viewerRole.setAttribute("aria-pressed",String(role==="viewer"));
    ui.senderRole.setAttribute("aria-pressed",String(role==="sender"));
    ui.viewerPanel.hidden=role!=="viewer";
    ui.senderPanel.hidden=role!=="sender";
    ui.previewInfo.textContent=role==="sender" ? "Preview kamera Anda. Akhiri sesi kapan saja untuk mematikan kamera." : "Video langsung, tidak direkam oleh halaman ini.";
    ui.offerIn.value="";
    ui.answerIn.value="";
    status("Belum ada sesi aktif.");
    updateControls();
  }
  function clearPreview() {
    ui.video.pause();
    ui.video.srcObject=null;
    ui.video.hidden=true;
    ui.placeholder.hidden=false;
    ui.play.hidden=true;
    cameraIndicator(false);
  }
  function showPreview(stream) {
    if (!stream) return;
    ui.video.srcObject=stream;
    ui.video.hidden=false;
    ui.placeholder.hidden=true;
    ui.video.play().catch(()=>{ui.play.hidden=false;});
  }
  function end(message="Sesi telah diakhiri. Kamera mati.", error=false) {
    generation++;
    const old=session;
    session=null;
    busy=false;
    if (old) {
      if (old.stream) old.stream.getTracks().forEach(t=>t.stop());
      if (old.interval) clearInterval(old.interval);
      if (old.disconnectTimer) clearTimeout(old.disconnectTimer);
      if (old.channel) {
        try { if (old.channel.readyState==="open") old.channel.send("end"); } catch (_) {}
        try { old.channel.close(); } catch (_) {}
      }
      old.pc.onconnectionstatechange=null;
      old.pc.oniceconnectionstatechange=null;
      old.pc.ontrack=null;
      old.pc.ondatachannel=null;
      old.pc.close();
    }
    clearPreview();
    ui.offerStage.hidden=true;
    ui.answerStage.hidden=true;
    for(const field of [ui.offerOut,ui.offerIn,ui.answerOut,ui.answerIn]) field.value="";
    ui.consent.checked=false;
    ui.sessionCode.textContent="";
    ui.timer.textContent="";
    status(message,error);
    updateControls();
  }
  function requireSupport() {
    if (!window.isSecureContext || !window.RTCPeerConnection || !window.crypto) throw new Error("Gunakan browser yang mendukung WebRTC melalui HTTPS.");
  }
  function makeSession(id,expires) {
    const pc=new RTCPeerConnection({iceServers});
    const s={id,expires,pc,connected:false,channel:null,stream:null,remoteStream:null,remoteLive:false,answerApplied:false};
    session=s;
    ui.sessionCode.textContent="Sesi "+id.slice(0,8).toUpperCase();
    function tick() {
      if (session!==s) return;
      const left=Math.ceil((s.expires-Date.now())/1000);
      if(left<=0){end("Waktu sesi habis. Kamera mati.");return;}
      ui.timer.textContent="Sisa "+Math.floor(left/60)+":"+String(left%60).padStart(2,"0");
    }
    s.interval=setInterval(tick,500);
    tick();
    pc.onconnectionstatechange=()=>{
      if(session!==s)return;
      if(pc.connectionState==="connected") {
        clearTimeout(s.disconnectTimer);
        s.connected=true;
        if(role==="viewer"&&!s.remoteLive) status("Perangkat terhubung. Menunggu pengguna menekan Mulai berbagi kamera.");
        if(role==="sender"&&!s.stream)status("Penerima terhubung. Centang persetujuan dan tekan Mulai berbagi kamera.");
      } else if (["failed","closed","disconnected"].includes(pc.connectionState)) {
        s.connected=false;
        if(s.stream || s.remoteLive || pc.connectionState!=="disconnected") {end("Koneksi terputus. Sesi dihentikan.",true);return;}
        clearTimeout(s.disconnectTimer);
        s.disconnectTimer=setTimeout(()=>{if(session===s&&!s.connected)end("Koneksi terputus. Sesi dihentikan.",true);},5000);
      }
      updateControls();
    };
    pc.oniceconnectionstatechange=()=>{
      if(session===s&&["failed","closed"].includes(pc.iceConnectionState)) end("Koneksi antarperangkat gagal. Coba jaringan lain.",true);
    };
    updateControls();
    return s;
  }
  function attachChannel(s,channel) {
    if(session!==s||channel.label!=="ahis-consent"||s.channel){channel.close();return;}
    s.channel=channel;
    channel.onopen=()=>{if(session===s)updateControls();};
    channel.onclose=()=>{if(session===s)end("Sesi ditutup oleh perangkat lain.");};
    channel.onerror=()=>{if(session===s)end("Sesi terputus.",true);};
    channel.onmessage=event=>{
      if(session!==s)return;
      if(event.data==="end"){end("Sesi diakhiri oleh perangkat lain.");return;}
      if(role==="viewer"&&event.data==="sharing"){
        s.remoteLive=true;
        cameraIndicator(true);
        if(s.remoteStream)showPreview(s.remoteStream);
        status("Pengguna telah mengaktifkan kamera. Video sedang dibagikan.");
      }
    };
  }
  function waitIce(pc) {
    if(pc.iceGatheringState==="complete") return Promise.resolve();
    return new Promise((resolve,reject)=>{
      const timer=setTimeout(()=>finish(new Error("Koneksi jaringan belum siap. Coba kembali.")),15000);
      function check(){if(pc.iceGatheringState==="complete")finish();}
      function finish(error){clearTimeout(timer);pc.removeEventListener("icegatheringstatechange",check);error?reject(error):resolve();}
      pc.addEventListener("icegatheringstatechange",check);
      check();
    });
  }
  function guard(s,serial){if(session!==s||generation!==serial)throw new Error("Sesi sudah berakhir.");}
  async function createOffer() {
    if(session||busy||role!=="viewer")return;
    const serial=++generation;
    busy=true;updateControls();status("Menyiapkan kode permintaan…");
    try {
      requireSupport();
      const s=makeSession(randomId(),Date.now()+duration);
      s.pc.addTransceiver("video",{direction:"recvonly"});
      attachChannel(s,s.pc.createDataChannel("ahis-consent"));
      s.pc.ontrack=e=>{
        if(session!==s||e.track.kind!=="video")return;
        s.remoteStream=e.streams[0]||new MediaStream([e.track]);
        if(s.remoteLive)showPreview(s.remoteStream);
        e.track.onended=()=>{if(session===s)end("Video telah dihentikan.");};
      };
      await s.pc.setLocalDescription(await s.pc.createOffer());
      await waitIce(s.pc);guard(s,serial);
      ui.offerOut.value=encode({v:1,type:"offer",id:s.id,expires:s.expires,sdp:s.pc.localDescription.sdp});
      ui.offerStage.hidden=false;
      status("Kirim kode permintaan kepada pengguna.");
    } catch(e){if(serial===generation)end(e.message||"Tidak dapat membuat permintaan.",true);}
    finally{if(serial===generation){busy=false;updateControls();}}
  }
  async function acceptOffer() {
    if(session||busy||role!=="sender")return;
    let packet;
    try{requireSupport();packet=decode(ui.offerIn.value,"offer");}catch(e){status(e.message,true);return;}
    const serial=++generation;
    busy=true;updateControls();status("Menyiapkan kode balasan. Kamera masih mati.");
    try {
      const s=makeSession(packet.id,packet.expires);
      s.pc.ondatachannel=e=>attachChannel(s,e.channel);
      await s.pc.setRemoteDescription({type:"offer",sdp:packet.sdp});
      guard(s,serial);
      const transceiver=s.pc.getTransceivers().find(t=>t.receiver.track.kind==="video");
      if(!transceiver)throw new Error("Tidak menemukan kanal video.");
      transceiver.direction="sendonly";
      s.sender=transceiver.sender;
      await s.pc.setLocalDescription(await s.pc.createAnswer());
      await waitIce(s.pc);guard(s,serial);
      ui.answerOut.value=encode({v:1,type:"answer",id:s.id,expires:s.expires,sdp:s.pc.localDescription.sdp});
      ui.answerStage.hidden=false;
      status("Kirim kode balasan. Tunggu hingga penerima terhubung.");
    }catch(e){if(serial===generation)end(e.message||"Tidak dapat menerima permintaan.",true);}
    finally{if(serial===generation){busy=false;updateControls();}}
  }
  async function connectAnswer() {
    const s=session,serial=generation;
    if(!s||busy||role!=="viewer"||s.answerApplied)return;
    let packet;
    try{
      packet=decode(ui.answerIn.value,"answer");
      if(packet.id!==s.id||packet.expires!==s.expires)throw new Error("Kode balasan tidak cocok dengan sesi ini.");
    }catch(e){status(e.message,true);return;}
    busy=true;updateControls();status("Menghubungkan perangkat…");
    try{
      await s.pc.setRemoteDescription({type:"answer",sdp:packet.sdp});
      guard(s,serial);s.answerApplied=true;ui.answerIn.value="";
    }catch(e){if(serial===generation)end(e.message||"Gagal menghubungkan sesi.",true);}
    finally{if(serial===generation){busy=false;updateControls();}}
  }
  async function startCamera() {
    const s=session,serial=generation;
    if(!s||busy||role!=="sender"||!s.connected||s.channel?.readyState!=="open"||s.stream||!ui.consent.checked||document.hidden||Date.now()>=s.expires)return;
    if(!navigator.mediaDevices?.getUserMedia){status("Browser tidak mendukung izin kamera melalui halaman ini.",true);return;}
    busy=true;updateControls();status("Menunggu izin kamera dari perangkat Anda.");
    let stream;
    try{
      stream=await navigator.mediaDevices.getUserMedia({video:{width:{ideal:640},height:{ideal:480},frameRate:{ideal:15,max:24}},audio:false});
      guard(s,serial);
      if(document.hidden||!ui.consent.checked||!s.connected||s.channel?.readyState!=="open"||Date.now()>=s.expires)throw new Error("Sesi tidak lagi aktif atau persetujuan dibatalkan.");
      const track=stream.getVideoTracks()[0];
      if(!track)throw new Error("Kamera tidak tersedia.");
      s.stream=stream;
      track.onended=()=>{if(session===s)end("Kamera berhenti. Sesi diakhiri.");};
      await s.sender.replaceTrack(track);
      guard(s,serial);
      if(document.hidden||!ui.consent.checked||s.channel.readyState!=="open")throw new Error("Persetujuan atau koneksi tidak aktif.");
      s.channel.send("sharing");
      showPreview(stream);cameraIndicator(true);status("Kamera sedang aktif dan video dibagikan kepada penerima.");
    }catch(e){
      if(stream)stream.getTracks().forEach(t=>t.stop());
      if(serial===generation)end(e.name==="NotAllowedError"?"Izin kamera ditolak. Tidak ada video yang dibagikan.":e.message||"Kamera tidak dapat digunakan.",true);
    }finally{if(serial===generation){busy=false;updateControls();}}
  }
  async function copy(field) {
    if(!field.value)return;
    try{await navigator.clipboard.writeText(field.value);status("Kode disalin. Bagikan hanya melalui percakapan pribadi.");}
    catch(_){field.focus();field.select();status("Pilih dan salin kode secara manual.");}
  }
  ui.viewerRole.addEventListener("click",()=>setRole("viewer"));
  ui.senderRole.addEventListener("click",()=>setRole("sender"));
  ui.create.addEventListener("click",createOffer);
  ui.accept.addEventListener("click",acceptOffer);
  ui.connect.addEventListener("click",connectAnswer);
  ui.share.addEventListener("click",startCamera);
  ui.copyOffer.addEventListener("click",()=>copy(ui.offerOut));
  ui.copyAnswer.addEventListener("click",()=>copy(ui.answerOut));
  ui.consent.addEventListener("change",()=>{
    if(session&&session.stream&&!ui.consent.checked){end("Persetujuan dibatalkan. Kamera mati.");return;}
    updateControls();
  });
  ui.stop.addEventListener("click",()=>end());
  ui.quickStop.addEventListener("click",()=>end());
  ui.play.addEventListener("click",()=>ui.video.play().then(()=>{ui.play.hidden=true;}).catch(()=>status("Preview tidak dapat diputar.",true)));
  document.addEventListener("visibilitychange",()=>{
    if(document.hidden&&role==="sender"&&(session?.stream||busy&&session?.sender&&ui.consent.checked))end("Halaman tidak aktif. Kamera dihentikan.");
    else updateControls();
  });
  window.addEventListener("pagehide",()=>{if(session||busy)end();});
  window.addEventListener("offline",()=>{if(session||busy)end("Perangkat offline. Sesi dihentikan.",true);});
  window.addEventListener("beforeunload",()=>{if(session?.stream)session.stream.getTracks().forEach(t=>t.stop());});
  updateControls();
})();
