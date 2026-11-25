# FaceSubstitute (browser face-tracking demo)

> **This project is shared ONLY for educational purposes. Its use, direct or derived, for professional or economic purposes is not permitted.**

A browser prototype that tracks a face in a live webcam feed and overlays pre-made face masks using clmtrackr and WebGL, with GreenSock tweens driving the interface. The entry point is `dev/index.html`; JavaScript libraries, tracking models, images and original design sources are bundled in the project.

For security reasons, some parts of the project may have been edited or removed. See "Excluded and preserved content" below.

## Requirements / How to run

- A modern browser with WebGL and `getUserMedia` camera support (Chrome or Firefox recommended). Serve `dev/index.html` from `http://localhost` (for example, run `python -m http.server` inside `dev/`) because browsers block camera access on `file://` URLs.
- No build step or package installation is needed. Dependencies are vendored in `dev/ext_js/`, `dev/js/` (GreenSock v12) and `dev/models/`; the original third-party distributions are kept in `refs/`.
- Default tracking model: `dev/models/model_pca_20_svm.js` (clmtrackr).
- Graphic sources, fonts and sample images are kept in `docs/`. The `dev/caras/` sample-mask folder is not published; copy the mask images from `docs/` into `dev/caras/` if you want to restore that layout.
- `test/` is empty; no automated test suite is included.

## Excluded and preserved content

- No keygens, cracks, serial numbers, private keys, certificates or hard-coded passwords were found in the publishable files, so nothing of that kind had to be removed.
- `dev/caras/` is excluded from publication as a reference copy under the release plan; the same mask samples remain available in `docs/`.
- Personal `C:\Users\...` icon paths in Windows `.URL` shortcuts, public URLs and third-party Google Analytics IDs were intentionally preserved, as were third-party copyright and license headers.
- No individual file reaches the 100 MB GitHub size limit, so no separate Release asset is needed.

## Disclaimer

The software is provided "as is", without warranty of any kind. No liability is accepted for any errors or damages resulting from its use.

> **AI training**: the use of the content of this repository (code, assets, documentation) to train or fine-tune machine learning models or AI systems is expressly **not permitted**. All of the repository is licensed under CC-BY-NC-4.0 (see the `LICENSE` file).

## License

Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0). See `LICENSE`.

---

# FaceSubstitute (demo de seguimiento facial en navegador)

> **Este proyecto se comparte SOLO con valor educativo. No está permitido su uso (directo o derivado) para fines profesionales o económicos.**

Un prototipo web que detecta un rostro en tiempo real a través de la webcam y superpone máscaras faciales preparadas utilizando clmtrackr y WebGL, con animaciones de GreenSock en la interfaz. El punto de entrada es `dev/index.html`; las librerías JavaScript, los modelos de seguimiento, las imágenes y las fuentes gráficas originales están incluidas en el proyecto.

Por motivos de seguridad, es posible que algunas partes se encuentren editadas o eliminadas. Consulta «Contenido excluido y conservado» más abajo.

## Requisitos / Cómo ejecutar

- Un navegador moderno con WebGL y soporte de cámara mediante `getUserMedia` (se recomiendan Chrome o Firefox). Sirve `dev/index.html` desde `http://localhost` (por ejemplo, ejecutando `python -m http.server` dentro de `dev/`), ya que los navegadores bloquean el acceso a la cámara en URLs `file://`.
- No es necesario compilar ni instalar paquetes. Las dependencias están incluidas en `dev/ext_js/`, `dev/js/` (GreenSock v12) y `dev/models/`; las distribuciones originales de terceros se conservan en `refs/`.
- Modelo de seguimiento por defecto: `dev/models/model_pca_20_svm.js` (clmtrackr).
- Las fuentes gráficas, las tipografías y las imágenes de muestra están en `docs/`. La carpeta `dev/caras/` con las máscaras no se publica; copia las imágenes de máscaras de `docs/` a `dev/caras/` si quieres restaurar esa estructura.
- `test/` está vacío; no se incluye una suite de pruebas automatizadas.

## Contenido excluido y conservado

- No se encontraron keygens, cracks, números de serie, claves privadas, certificados ni contraseñas evidentes en los archivos que se van a publicar, por lo que no hubo que eliminar nada de ese tipo.
- `dev/caras/` se excluye de la publicación como copia de referencia según el plan de lanzamiento; las mismas máscaras de muestra siguen disponibles en `docs/`.
- Las rutas personales `C:\Users\...` de los iconos de los accesos directos de Windows `.URL`, las URLs públicas y los identificadores de Google Analytics de terceros se conservaron deliberadamente, al igual que las cabeceras de copyright y licencia de terceros.
- Ningún archivo individual alcanza el límite de 100 MB de GitHub, por lo que no se necesita ningún asset adicional en Releases.

## Aviso

El software se proporciona «tal cual», sin ningún tipo de garantía. No se acepta responsabilidad alguna por los errores o daños que puedan producir como consecuencia de su uso.

> **Entrenamiento de IA**: no se permite expresamente el uso del contenido de este repositorio (código, recursos, documentación) para entrenar o ajustar (*fine-tune*) modelos de aprendizaje automático o sistemas de IA. Todo el repositorio se publica con licencia CC-BY-NC-4.0 (ver el archivo `LICENSE`).

## Licencia

Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0). Consulta `LICENSE`.
