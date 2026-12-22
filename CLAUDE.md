# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Repositorio **público**: no incluir datos de clientes, credenciales, respaldos ni certificados.

Reúne varios proyectos independientes. Leer el README del que se va a tocar:

| Carpeta | Qué es |
|---|---|
| `easySoft/` | ERP de escritorio, C# Windows Forms, .NET Framework 4.8 |
| `Restaurante/alpSAAB/` | Mesas, cocina y prefacturas, VB.NET, con servicio Windows de impresión |
| `TimbradoSRI/` | Prototipos históricos de firma y SOAP del SRI |
| `Facturacion/` | Origen del motor de facturación, trasladado al repositorio Mercurio; el desarrollo continúa allí |
| `docs/base-datos/` | Diccionario, auditorías y vistas de la base heredada |

La visión es un ERP web en .NET 10 con ASP.NET Core, Razor y SQL Server. Está registrada como preferencia, sin implementación iniciada.

## Comandos

ERP, desde Developer PowerShell de Visual Studio:

```powershell
msbuild easySoft/easySoft.sln /t:Restore /p:RestorePackagesConfig=true
msbuild easySoft/easySoft.sln /t:Build /p:Configuration=Release
msbuild tests/Regression.csproj /t:Build /p:Configuration=Release
& ./tests/bin/Release/Regression.exe
```

Restaurante, desde `Restaurante/alpSAAB`: `.\tools\verify.ps1` compila Debug y Release y ejecuta sus pruebas. Un clon limpio necesita antes las DLL descritas en `lib/DEPENDENCIES.md`.

Las pruebas locales no conectan a las bases ni imprimen. Acceso, reportes y archivos bancarios exigen la base y los RDLC originales.

## Arquitectura del ERP

- `GUI` es el ejecutable; `Negocio` y `Datos`, las capas intermedias; `DLIB`, utilidades y seguridad. `proof` es auxiliar.
- Una base central guarda empresas, usuarios, permisos y menús; cada empresa tiene su propia base, con la conexión en `empresas.connstring`.
- Consultas, reportes y menús se definen como datos en SQL, así que parte del comportamiento no está en el código.
- La conexión raíz viene de `EASYSOFT_ROOT_CONNECTION`. Se exige cifrado y se rechaza `sa`.
- Las contraseñas usan `DLIB.PasswordSecurity.Hash` en `usuarios.userpwdhash`. Migrarlas es irreversible para los clientes antiguos: ver README.

La base heredada no declara claves foráneas; las relaciones se deducen de rutinas y consultas. Las tablas conservan sus nombres originales y las vistas descriptivas se añaden encima. Consultar `docs/base-datos/README.md` antes de proponer cambios.
