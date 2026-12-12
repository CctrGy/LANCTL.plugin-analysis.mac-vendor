# MAC Vendor Resolver

Complemento LCP de LANCTL que resuelve fabricantes mediante el prefijo de una
dirección MAC. El escaneo usa siempre la caché local; Internet solo se utiliza
al ejecutar una actualización explícita desde los registros públicos oficiales
IEEE MA-L, MA-M y MA-S.

```bat
lanctl mac-vendor resolve 00:0C:29:AA:BB:CC
lanctl mac-vendor list
lanctl mac-vendor add 001122 "Fabricante local"
lanctl mac-vendor add FA758937BE52 "Móvil Yuyu" --force
lanctl mac-vendor remove 001122
lanctl mac-vendor update
```

Las reglas personalizadas pueden contener prefijos de 24, 28 o 36 bits, o una
MAC completa de 48 bits. Gana siempre la coincidencia más larga. `update`
descarga exclusivamente las listas oficiales configuradas en el complemento y
conserva las reglas locales que no colisionan con IEEE.

El runtime es `trusted` porque registra funciones Python, escribe su caché y
puede descargar la actualización. Debe habilitarse expresamente con confianza.


## Repositorio independiente

El código de este plugin se mantiene separado de LANCTL. Para desarrollar en
checkouts hermanos:

```powershell
python -m pip install -e ../lanctl
python -m pip install -r requirements-dev.txt
python -m pytest -q
python tools/build.py
```

La dependencia de desarrollo es el SDK/Core de LANCTL instalado; su código no
se copia a este repositorio. `tools/build.py` genera el paquete en `dist/` y
excluye Git, herramientas, tests y secretos. Para firmarlo, añade
`--signing-key RUTA_A_CLAVE_PRIVADA`, guardando la clave fuera del repositorio.
Los plugins trusted requieren firma y confianza explícita para activarse.

Publica el `.lcp` como artefacto de una versión. El repositorio LANCTL consume
paquetes de versiones concretas, no necesita incluir estas fuentes.
