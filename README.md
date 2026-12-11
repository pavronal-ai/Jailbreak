# PS4 14.00 – 14.02 Jailbreak (Afterglow + GoldHEN)

![Firmware](https://img.shields.io/badge/Firmware-14.00%20%7C%2014.01%20%7C%2014.02-blue)
![Método](https://img.shields.io/badge/Método-Navegador%20(WebKit)-orange)
![Payload](https://img.shields.io/badge/Payload-GoldHEN%202.4b18.14-green)
![Estado](https://img.shields.io/badge/Estado-Funcional%20(no%20permanente)-yellow)

Repositorio con los archivos necesarios para ejecutar la cadena de exploit **Afterglow** desde el navegador de la PS4 y cargar **GoldHEN** en consolas con firmware **14.00, 14.01 o 14.02**.

> ⚠️ **Lee esto antes de empezar:** el jailbreak **NO es permanente**. Al reiniciar o apagar la consola se pierde y hay que volver a ejecutarlo. Algunos intentos fallan y provocan cuelgues: es normal, reinicia y reintenta.

---

## Índice

- [Compatibilidad](#compatibilidad)
- [Requisitos](#requisitos)
- [Contenido del repositorio](#contenido-del-repositorio)
- [Instalación / uso](#instalación--uso)
  - [Método A – Host público](#método-a--host-público)
  - [Método B – Host local (offline)](#método-b--host-local-offline)
- [Verificar que funcionó](#verificar-que-funcionó)
- [Bloquear actualizaciones](#bloquear-actualizaciones)
- [Solución de problemas](#solución-de-problemas)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Créditos](#créditos)
- [Aviso legal](#aviso-legal)
- [Licencia](#licencia)

---

## Compatibilidad

| Firmware | Soporte | Notas |
|----------|---------|-------|
| 14.00 | ✅ | Cadena Afterglow original |
| 14.01 | ✅ | Misma cadena |
| 14.02 | ✅ | Requiere GoldHEN 2.4b18.14 o superior |
| 14.03+ | ❌ | Sin soporte público |
| ≤ 13.xx | ⚠️ | Usa el host correspondiente a tu firmware |

**Modelos:** PS4 Fat, Slim y Pro.
**Importante:** el firmware debe coincidir exactamente. No actualices "por si acaso": no hay downgrade por los ajustes normales.

---

## Requisitos

- PS4 con firmware **14.00 – 14.02**.
- Acceso a la aplicación **Navegador de Internet**.
- Conexión a internet para el primer uso (o un host local, ver Método B).
- Un **pendrive USB** formateado en **exFAT** solo si vas a instalar el host localmente.
- Un PC/Mac para el Método B.

---

## Contenido del repositorio

```
/
├── index.html              # Host del exploit (Afterglow)
├── payloads/
│   └── goldhen.bin         # Payload GoldHEN 2.4b18.14
├── cache/                  # Archivos para cacheo offline
└── README.md
```

Todos los archivos se sirven **estáticamente**; no necesitas backend ni PHP.

---

## Instalación / uso

### Método A – Host público

El más rápido. No requiere PC ni USB.

1. En la PS4 ve a **Ajustes → Sistema → Información del sistema** y confirma tu firmware.
2. Abre el **Navegador de Internet**, pulsa **OPTIONS** y borra el historial, cookies y datos del sitio.
3. Entra a uno de estos hosts:
   - `https://<TU_USUARIO>.github.io/<TU_REPO>/`
   - Respaldo: `https://webkitty.arabpixel.net/`
4. Espera a que la caché llegue al **100%**.
5. Selecciona **GoldHEN** y pulsa **Start**.
6. **No toques la consola** hasta que aparezca la notificación de carga.

### Método B – Host local (offline)

Recomendado si quieres evitar depender de la red.

1. Descarga el repo completo (`Code → Download ZIP`) y descomprímelo en la raíz de un USB en exFAT.
2. Conecta el USB a la PS4.
3. Abre el navegador y ve a `file:///usb0/index.html` (o `usb1`, `usb2` según el puerto).
4. Sigue los pasos 4–6 del Método A.
5. Opcional: guarda la página en marcadores para no reescribir la ruta.

> También puedes servirlo desde un PC en la misma red: `python3 -m http.server 8080` en la carpeta del repo y acceder desde la PS4 a `http://<IP_DEL_PC>:8080`.

---

## Verificar que funcionó

Señales de éxito:

- Notificación **"GoldHEN loaded"** en pantalla.
- Aparece **Debug Settings** en Ajustes (o el menú de GoldHEN con `L3 + R3` / según build).
- El payload se mantiene activo hasta reiniciar.

Si no aparece ninguna de estas señales, el exploit no completó: reinicia y reintenta.

---

## Bloquear actualizaciones

Para no salir del rango soportado, configura DNS manual en **Ajustes → Red → Configurar conexión a internet → Personalizada**:

- DNS primario: `62.210.38.117`
- DNS secundario: *(vacío)*

Esto redirige a un host de jailbreak y bloquea los servidores de Sony. Alternativa: desactiva la actualización automática en **Ajustes → Sistema → Actualización automática**.

---

## Solución de problemas

| Síntoma | Solución |
|---------|----------|
| "Not enough memory" | Pulsa **OK** y vuelve a darle a **Start** |
| Página congelada | Vuelve atrás y pulsa **Start** de nuevo |
| Consola congelada / pantalla negra | Mantén el botón de encendido hasta apagarla, enciende y reintenta |
| Errores de certificado SSL | Corrige fecha y hora en Ajustes; si se repiten, cambia la pila CR2032 |
| Falla siempre en el mismo punto | Prueba otro host, limpia caché y cookies, o usa el Método B |
| Tras reiniciar no abren los juegos | Es lo esperado: vuelve a ejecutar el exploit |
| Se apaga sola | Kernel panic típico de WebKit; reinicia y reintenta |

Consejo: si falla 5–6 veces seguidas, descansa un rato o cambia de host. La fiabilidad depende de la consola y del estado del sistema.

---

## Preguntas frecuentes

**¿Es permanente?**
No. Es por sesión. Usa **modo reposo** en lugar de apagar para conservar el estado.

**¿Necesito USB o PC?**
Solo para el Método B. El Método A funciona únicamente con el navegador.

**¿Puedo usar PSN?**
Sí, con riesgos. Evita trampas online y no vincules cuentas importantes si te preocupa.

**¿Instala juegos?**
No. Esto solo carga GoldHEN; la instalación de PKG es un proceso aparte.

**¿Puedo volver atrás?**
Sí: reinicia y arrancas en firmware limpio. Para volver al jailbreak, ejecuta el exploit otra vez.

**¿Se daña la consola?**
No. Los reinicios forzados no la estropean.

---

## Créditos

- **well0nez** y **m0zz** — cadena de exploit Afterglow (WebKit + kernel).
- **SiSTRo** y equipo **GoldHEN** — payload Homebrew Enabler.
- **ArabPixel** y colaboradores de **WebKitty** — proyecto de host de exploits.
- Comunidad de homebrew e investigación de seguridad de PS4.

Este repositorio solo **empaqueta y sirve** el trabajo de los autores anteriores.

---

## Aviso legal

- No se distribuye software de Sony.
- Usa el jailbreak bajo tu propio riesgo; no hay garantía de estabilidad.
- GoldHEN se publica bajo sus propias licencias (GPL). Consulta el repositorio original.

---

## Licencia

Los archivos propios de este repo: **MIT**.
Los componentes de terceros conservan su licencia original.
