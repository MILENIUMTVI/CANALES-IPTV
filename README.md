# CANALES-IPTV
LISTA DE CANALES IPTV
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Reproductor de Canales</title>
</head>
<body>
  <div id="iptv-widget" style="font-family: Arial, sans-serif; max-width: 820px; margin: 0 auto; padding: 16px; color: #1f2937;">
    <h3 style="margin-bottom: 10px;">Reproductor de Canales</h3>

    <video id="iptv-video" controls playsinline style="width: 100%; max-height: 440px; background: #000; border-radius: 8px;">
      Tu navegador no soporta la reproducción de video.
    </video>

    <div id="iptv-status" style="margin: 10px 0; padding: 10px 12px; background: #f3f4f6; border-radius: 6px; font-size: 14px;">
      Selecciona un canal para comenzar.
    </div>

    <div id="iptv-externo-box" style="display: none; margin-bottom: 12px;">
      <a id="iptv-externo-link" href="#" target="_blank" rel="noopener noreferrer"
         style="display: inline-block; padding: 9px 14px; background: #2563eb; color: #fff; text-decoration: none; border-radius: 6px; font-size: 14px; font-weight: bold;">
        Abrir señal en reproductor externo / VLC
      </a>
    </div>

    <div style="display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 12px;">
      <select id="iptv-grupo" style="padding: 8px 10px; border: 1px solid #d1d5db; border-radius: 6px; background: #fff;">
        <option value="Todos">Todas las categorías</option>
      </select>
      <input id="iptv-buscar" type="search" placeholder="Buscar canal..." style="flex: 1; min-width: 180px; padding: 8px 10px; border: 1px solid #d1d5db; border-radius: 6px;">
    </div>

    <div id="iptv-lista" style="display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 8px;"></div>
  </div>

  <script src="https://cdn.jsdelivr.net/npm/hls.js@1"></script>
  <script>
    (function () {
      const CANALES = [
        { nombre: "Telemilenium", grupo: "General", url: "https://app.viloud.tv/hls/live/c8984eee3163b175a0c725860f53749d/master.m3u8" },
        { nombre: "Voz de América", grupo: "General", url: "https://voa-ingest.akamaized.net/hls/live/2033866/tvmc01/playlist.m3u8" },
        { nombre: "Telemilenium 2", grupo: "General", url: "https://571561.gvideo.io/cmaf/571561_2798196/master.m3u8" },
        { nombre: "Telemilenium 3", grupo: "General", url: "https://app.viloud.tv/hls/live/fa28724c715bb373296ca57a2dcd551c/master.m3u8" },
        { nombre: "Telemilenium 4", grupo: "General", url: "https://app.viloud.tv/hls/live/8823313f19b20ef55dea4f3ad8a4cab7/master.m3u8" },
        { nombre: "Telemilenium 5", grupo: "General", url: "https://app.viloud.tv/hls/live/119c56a41cef4bf9b47e6d600cc70a63/master.m3u8" },
        { nombre: "Telemilenium 6", grupo: "General", url: "https://app.viloud.tv/hls/live/9b581f1a36e8f641fcc163eb47d9122b/master.m3u8" },
        { nombre: "DW", grupo: "General", url: "https://dwamdstream104.akamaized.net/hls/live/2015530/dwstream104/index.m3u8" },
        { nombre: "Milenium Televisión (Ecuador)", grupo: "Ecuador", url: "https://app.viloud.tv/hls/channel/c8984eee3163b175a0c725860f53749d.m3u8" },
        { nombre: "Ecuador TV", grupo: "Ecuador", url: "https://video-eu1.streamerr.co/hls/s64029a8fdf/live.m3u8" },
        { nombre: "Unsión TV (Cuenca)", grupo: "Ecuador", url: "http://provedores.unsion.tv:8081/srt/1/playlist.m3u8" },
        { nombre: "BOM Cine", grupo: "Cine y Variedades", url: "https://squirrel.cdn.plenitas.pro/bomcine/hls/master.m3u8" },
        { nombre: "DW Español", grupo: "Noticias Internacionales", url: "https://dwamdstream104.akamaized.net/hls/live/2015530/dwstream104/master.m3u8" },
        { nombre: "France 24 Español", grupo: "Noticias Internacionales", url: "https://live.france24.com/hls/live/2037220-b/F24_ES_HI_HLS/master_5000.m3u8" },
        { nombre: "RTVE 24 Horas (España)", grupo: "Noticias Internacionales", url: "https://rtvelivestream.rtve.es/rtvesec/24h/24h_main_dvr.m3u8" },
        { nombre: "CGTN Español", grupo: "Noticias Internacionales", url: "https://espanol-liveali.cgtn.com/hls/LSveOGBaBw41Ea7ukkVAUdKQ220802LSTexu6xAuFH8VZNBLE1ZNEa220802cd/playlist.m3u8" },
        { nombre: "teleSUR", grupo: "Noticias Internacionales", url: "https://mblesmain01.telesur.ultrabase.net/mbliveMain/hd/playlist.m3u8" },
        { nombre: "Canal 26 (Argentina)", grupo: "Noticias Internacionales", url: "https://stream-gtlc.telecentro.net.ar/hls/canal26hls/main.m3u8" },
        { nombre: "Todo Noticias TN (Argentina)", grupo: "Noticias Internacionales", url: "https://live-01-02-tn.vodgc.net/TN24/index.m3u8" },
        { nombre: "3CatInfo (España)", grupo: "Noticias Internacionales", url: "https://directes-tv-int.3catdirectes.cat/live-origin/canal324-hls/master.m3u8" },
        { nombre: "RTVE La 1 (España)", grupo: "Variedades y Cultura", url: "https://rtvelivestream.rtve.es/rtvesec/la1/la1_main_dvr.m3u8" },
        { nombre: "RTVE La 2 (España)", grupo: "Variedades y Cultura", url: "https://rtvelivestream.rtve.es/rtvesec/la2/la2_main_dvr.m3u8" },
        { nombre: "Canal Once (México)", grupo: "Variedades y Cultura", url: "https://vivo.canaloncelive.tv/alivepkgr3/ngrp:cepro_all/playlist.m3u8" },
        { nombre: "Canal 22 Internacional (México)", grupo: "Variedades y Cultura", url: "https://5fc584f3f19c9.streamlock.net/canal22/smil:canal22.smil/playlist.m3u8" },
        { nombre: "TV Pública (Argentina)", grupo: "Variedades y Cultura", url: "https://cntlnk-main-edge-access.secure.footprint.net/entrypoint/c7_vivo01_dai_source-20001_all_1080p.m3u8" },
        { nombre: "NASA TV Pública", grupo: "Ciencia y Documentales", url: "https://ntv1.akamaized.net/hls/live/2014075/NASA-NTV1-HLS/master.m3u8" },
        { nombre: "EWTN USA", grupo: "Religión y Variedades", url: "https://cdn3.wowza.com/1/SmVrQmZCUXZhVDgz/b3J3MFJv/hls/live/playlist.m3u8" },
        { nombre: "RTVE Teledeporte (España)", grupo: "Deportes", url: "https://rtvelivestream.rtve.es/rtvesec/tdp/tdp_main_dvr.m3u8" },
        { nombre: "TRT Haber", grupo: "Internacional", url: "https://tv-trthaber.medya.trt.com.tr/master.m3u8" },
        { nombre: "TRT World (Inglés)", grupo: "Internacional", url: "https://tv-trtworld.medya.trt.com.tr/master.m3u8" }
      ];

      const video = document.getElementById("iptv-video");
      const status = document.getElementById("iptv-status");
      const externoBox = document.getElementById("iptv-externo-box");
      const externoLink = document.getElementById("iptv-externo-link");
      const selectGrupo = document.getElementById("iptv-grupo");
      const inputBuscar = document.getElementById("iptv-buscar");
      const listaEl = document.getElementById("iptv-lista");
      let hls = null;

      const grupos = [...new Set(CANALES.map((c) => c.grupo))];
      grupos.forEach((g) => {
        const opt = document.createElement("option");
        opt.value = g;
        opt.textContent = g;
        selectGrupo.appendChild(opt);
      });

      function mostrarFallbackExterno(canal, motivo) {
        status.textContent = motivo;
        externoLink.href = canal.url;
        externoBox.style.display = "block";
      }

      function reproducir(canal) {
        externoBox.style.display = "none";
        status.textContent = "Cargando: " + canal.nombre + "...";

        if (hls) {
          hls.destroy();
          hls = null;
        }
        video.removeAttribute("src");
        video.load();

        if (window.location.protocol === "https:" && canal.url.startsWith("http://")) {
          mostrarFallbackExterno(
            canal,
            canal.nombre + " usa http:// inseguro y el navegador web lo bloquea. Ábrelo con el botón de abajo:"
          );
          return;
        }

        if (window.Hls && window.Hls.isSupported()) {
          hls = new window.Hls({
            enableWorker: true,
            lowLatencyMode: false,
            maxBufferLength: 30,
            xhrSetup: function (xhr) {
              xhr.withCredentials = false;
            }
          });

          hls.loadSource(canal.url);
          hls.attachMedia(video);

          hls.on(window.Hls.Events.MANIFEST_PARSED, () => {
            video.play().then(() => {
              status.textContent = "Reproduciendo: " + canal.nombre;
            }).catch(() => {
              status.textContent = "Listo: " + canal.nombre + " (pulsa el botón Play en el video).";
            });
          });

          hls.on(window.Hls.Events.ERROR, (_event, data) => {
            if (data.fatal) {
              if (data.type === window.Hls.ErrorTypes.MEDIA_ERROR) {
                hls.recoverMediaError();
                return;
              }
              mostrarFallbackExterno(
                canal,
                "El servidor de " + canal.nombre + " bloquea reproducción web (CORS/Geo) o está fuera de línea. Prueba abrirlo externamente:"
              );
            }
          });
        } else if (video.canPlayType("application/vnd.apple.mpegurl")) {
          video.src = canal.url;
          video.play().then(() => {
            status.textContent = "Reproduciendo: " + canal.nombre;
          }).catch(() => {
            mostrarFallbackExterno(canal, "Pulsa Play o abre " + canal.nombre + " en el reproductor externo:");
          });
        } else {
          mostrarFallbackExterno(canal, "Este dispositivo requiere abrir " + canal.nombre + " en un reproductor externo:");
        }
      }

      function renderLista() {
        const grupoSel = selectGrupo.value;
        const texto = inputBuscar.value.trim().toLowerCase();
        listaEl.innerHTML = "";

        const filtrados = CANALES.filter((c) => {
          const matchGrupo = grupoSel === "Todos" || c.grupo === grupoSel;
          const matchTexto = !texto || c.nombre.toLowerCase().includes(texto) || c.grupo.toLowerCase().includes(texto);
          return matchGrupo && matchTexto;
        });

        filtrados.forEach((canal) => {
          const btn = document.createElement("button");
          btn.type = "button";
          btn.style.cssText = "text-align:left;padding:10px;border:1px solid #d1d5db;border-radius:6px;background:#fff;cursor:pointer;";
          btn.innerHTML = "<strong>" + canal.nombre + "</strong><br><small style='color:#6b7280;'>" + canal.grupo + "</small>";
          btn.addEventListener("click", () => reproducir(canal));
          listaEl.appendChild(btn);
        });

        if (!filtrados.length) {
          listaEl.innerHTML = "<p style='color:#6b7280;'>No hay canales que coincidan con el filtro.</p>";
        }
      }

      selectGrupo.addEventListener("change", renderLista);
      inputBuscar.addEventListener("input", renderLista);
      renderLista();
    })();
  </script>
</body>
</html>
