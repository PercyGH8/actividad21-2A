---
layout: post
title: "Publicar un blog estático en Amazon S3"
author: "Percy Guitens"
categories: aws
tags: [s3, jekyll, hosting]
image: s3-bucket.png
---

En esta práctica publiqué un blog de Jekyll usando **solo Amazon S3** como servidor web, sin CDN ni HTTPS.

## Pasos principales

1. Compilar el sitio en local con `baseurl: ""`.
2. Crear el bucket y desactivar el bloqueo de acceso público.
3. Activar el alojamiento de sitios web estáticos.
4. Añadir una política de lectura pública.
5. Subir el contenido de `_site`.

![Bucket de S3 con el sitio subido]({{ site.baseurl }}/assets/img/s3-bucket.png)

> Lo que más me enseñó: S3 no compila nada, solo entrega los archivos que le subes.
