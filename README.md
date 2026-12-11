# Generador de Firmas de Correo - MetroTec

Herramienta para que cada colaborador de MetroTec arme su firma de correo institucional, igual para todos y lista para pegar en Gmail, Outlook o el webmail.

**Usarla:** https://desarrollo-metrotec.github.io/

## Cómo se usa

1. Completá nombre, cargo, email y (opcional) teléfono. Con `;` en el cargo cortás la línea donde quieras.
2. Foto: en **Preparar la foto** elegí una imagen, ajustá el encuadre y descargá el PNG redondo. Subilo a Google Drive, compartilo como *Cualquier persona con el enlace* y pegá el link en **Link de la foto**.
3. Tocá **Copiar firma** y pegala en la configuración de firma de tu correo. La pestaña *Cómo instalarla* tiene los pasos para cada programa.

## Por qué está armada así

La firma viaja dentro de cada respuesta citada, pasando por distintos programas de correo. Para que no se rompa:

- **Imágenes en este mismo sitio** (`img/`), con URL absolutas `https://desarrollo-metrotec.github.io/img/...`. Nada de imágenes de terceros ni incrustadas.
- **Sin `align` en la tabla principal**: en HTML de correo eso hace flotar la firma y se desarma dentro de las citas.
- **Liviana** (alrededor de 5 KB): Gmail corta los mensajes de más de ~102 KB y cada respuesta vuelve a citar todas las firmas anteriores.
- **Links directos** (`<a><img></a>`) y acentos como entidades HTML.
- **Copiar firma** pone en el portapapeles el HTML exacto. Copiar con Ctrl+A desde una página le agrega los estilos de esa página.

El borde curvo del panel, los halos y la foto redonda son CSS (`border-radius`, `rgba`). Outlook de escritorio no los soporta: ahí el panel se ve naranja liso y recto, y la foto cuadrada con borde blanco.

## Mantenimiento

- `index.html`: formulario, vista previa y la función `armarFirma()`, que arma el HTML de la firma. Dirección, web y redes están en `EMPRESA`.
- `img/`: íconos, logo TOTVS e imagen "sin foto", a 3x de su tamaño en pantalla. El diseño actual usa `linea-*.png`, `red-*.png`, `sin-foto-gris.png` y `logo-metrotec-blanco.png` (sale de `tools/metrotec-original-w.png`, el logo de metrotec.com.ar, pasado a blanco). **No borrar ni pisar** `icono-*.png` ni `sin-foto.png`: los usan las firmas del diseño anterior que la gente ya tiene pegadas.
- `tools/iconos.html`: genera esos PNG (glifos de Feather Icons, licencia MIT). Para cambiar un color, editar `COLORES`, abrir la página y descargar el ícono.

Al cambiar la firma, cada persona tiene que volver a copiarla y pegarla en su correo. Los mensajes ya enviados no cambian.

---

*Desarrollado por **Franco Tomás Tillard** (MetroTec) para uso interno de **MetroTec**.*
