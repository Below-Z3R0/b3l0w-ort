# Construir y publicar las imágenes base

Este documento es para quien publica. El usuario de la imagen solo necesita
`## Variantes` y `## Consumo desde una app` del [README](../README.md).

## Build local

```sh
docker build -f docker/base.Dockerfile --target base-cpu   -t b3l0w-ort:cpu-1.31 .
docker build -f docker/base.Dockerfile --target base-cuda  -t b3l0w-ort:cuda-1.31 .
docker build -f docker/base.Dockerfile --target base-intel -t b3l0w-ort:intel-1.31 .
docker build -f docker/base.Dockerfile --target base-amd   -t b3l0w-ort:amd-1.31 .
```

El workflow `.github/workflows/ort.yml` hace las cuatro variantes en matrix.
Cada variante corre en su propia VM; no se borra nada a mano: el runner se
destruye al terminar el job.

## Publicar

El workflow es `workflow_dispatch`. Antes de correrlo:

1. Subir la versión en `ORT_VERSION` (o el tag de la base).
2. Verificar que las cuatro variantes construyen en local, al menos `cpu`.
3. Disparar el workflow y esperar los cuatro jobs.

Los tags publicados siguen el patrón `<variante>-<versión de ORT>`. Un tag de
app debe declarar con qué base se construyó (label o digest en el manifiesto).

## Qué obliga a reconstruir

- Subir `ORT_VERSION`, OpenVINO o ROCm.
- Cambiar la base de una variante (Debian, CUDA, runtime de OpenVINO).

Un cambio de app **no** toca este repo.

## Verificar una imagen publicada

```sh
docker pull ghcr.io/below-z3r0/b3l0w-ort:intel-1.31
docker run --rm ghcr.io/below-z3r0/b3l0w-ort:intel-1.31 \
  sh -lc 'id && echo "$ARGOS_ORT_LIB" && ldd "$ARGOS_ORT_LIB" | head'
```

La app debe incluir su propio entrypoint; la base deja `tini`, usuario `argos`,
`/home/argos` y `ARGOS_ORT_LIB` como convención compartida.
