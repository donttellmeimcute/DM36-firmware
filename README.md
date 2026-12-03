# XE1POC DM36 Firmware

Port experimental del firmware multimodo de **lyra XE1POC** para el **Baofeng DM-36**. Usa el soporte de placa desarrollado por Joshua Fuller y los colaboradores de RadioFoundry.

- [Binario de banco, manifiesto y sumas SHA-256](https://github.com/donttellmeimcute/DM36-firmware/actions/workflows/firmware.yml). Abre una ejecución exitosa de `main` y descarga el artefacto `dm36-bringup-no-codec`.
- [Notas de compilación, revisión de placa y pruebas](docs/dm36.md).
- [Avisos de licencia y créditos de RadioFoundry](integration/dm36).
- [Documentación original del DM-32UV](https://github.com/donttellmeimcute/DM32-nxdn-p25).

## Compilar

```sh
python3 tools/build_current.py --board dm36
```

La imagen completa compila FM, DMR, P25, NXDN48/96, YSF, M17 y D-STAR. El puerto actual está dirigido a la placa **DM36-C7000-V2.0**. El primer arranque y la interoperabilidad por RF de esta compilación requieren pruebas en un DM-36 físico.

La imagen de banco se genera sin el códec AMBE. El perfil de códec DM36.NRFB.01.020 se usa con el respaldo de la memoria de programa del equipo. El primer arranque usa el perfil DM36 del cargador ROM y requiere respaldos verificados de ambas memorias.
