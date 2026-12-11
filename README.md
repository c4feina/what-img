# what-img

Un script chico en Python para revisar los metadatos de imágenes propias. Lo hice para practicar el manejo de archivos, Pillow y argumentos por terminal.

Lee JPEG, PNG, TIFF, WebP, BMP y GIF; muestra datos del archivo y metadatos disponibles. También permite guardar la salida en JSON.

## Uso

```bash
python -m pip install Pillow
python Metatest.py --help
python Metatest.py imagen.jpg
```

No todas las imágenes tienen los mismos metadatos. Usá archivos propios o con permiso; pueden contener información privada.
