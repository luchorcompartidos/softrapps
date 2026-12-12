# Flujo de trabajo — Softr Launcher

@DESARROLLO.md

- Del repo home (luchorcompartidos/home) leer solo las guías que la ficha de DESARROLLO.md marca y que apliquen a la tarea. De `GUIA-TECNICA.md`, solo la sección del tema.
- `APK-DISPOSITIVOS-VIEJOS.md`: solo si la ficha dice "Dispositivos viejos: Sí" y el cambio toca compilación, compatibilidad o algo que se prueba en las tablets.
- `CHANGELOG.md` y `DESARROLLO-TECNICO.md`: no se leen salvo que la tarea lo necesite (y entonces solo la parte del tema).

## Cierre (obligatorio, en este orden)
1. DESARROLLO.md: actualizar ficha (versión), etapa y pendientes; anotar en "Decisiones vigentes" lo que se decidió en este chat; sacar lo terminado y pasarlo a `CHANGELOG.md` (una línea por versión, lo más nuevo arriba).
2. Si "Dispositivos viejos: Sí": revisar si lo hecho deja algo nuevo para `plantilla/APK-DISPOSITIVOS-VIEJOS.md` del repo home y, si corresponde, actualizarla y subirla. Si se aprendió algo que sirve para otras apps: sumarlo a `plantilla/GUIA-TECNICA.md` del repo home.
3. Subir todo a main (con el tipo de Release que corresponda).
4. Mensaje para el próximo chat, en el formato de las preferencias del usuario. La "Tarea" es el primer pendiente de DESARROLLO.md.
