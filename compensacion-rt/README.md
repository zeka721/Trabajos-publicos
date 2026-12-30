<p align="center"><img src="capturas/icono.png" width="110" alt="Icono de Compensación RT"></p>

<h1 align="center">Compensación RT</h1>

<p align="center">
App Android para estudiar interrupciones en radioterapia externa:<br>
cuánta dosis biológica se pierde con la parada y qué cambia al agregar sesiones.
</p>

<p align="center">
<a href="https://github.com/zeka721/Trabajos-publicos/releases/download/compensacion-rt-v1.6.2/compensacion-rt-publica.apk"><b>⬇️ Descargar el APK</b></a> ·
Versión 1.6.2 · Android 7.0 o superior · Funciona sin Internet
</p>

<p align="center">
<img src="capturas/datos.png" width="23%" alt="Pantalla Datos: tumor, esquema prescrito e interrupción">
<img src="capturas/panel.png" width="23%" alt="Pantalla Panel: comparación de los tres métodos">
<img src="capturas/estudio.png" width="23%" alt="Pantalla Estudio: ajuste de la pauta después de la parada">
<img src="capturas/informe.png" width="23%" alt="Pantalla Informe: datos para el PDF">
</p>

## Qué hace

Cuando un tratamiento de radioterapia se interrumpe, el tumor puede repoblarse
durante los días sin dosis. La app calcula ese efecto con el modelo
lineal-cuadrático y lo compara con el plan original.

- **Tres métodos lado a lado:** Albireo, RCR 2019 y Actualizado (parámetros revisados con la literatura).
- **BED del tumor:** objetivo del plan sin parada, valor con la parada y pérdida.
- **Estudio interactivo:** cambie las fracciones, la dosis por fracción o los días de tratamiento y vea el efecto al instante.
- **Órganos de riesgo:** dosis física, EQD2 y BED finales frente al plan.
- **Informe PDF:** con su logo, sede, médico solicitante e imagen de firmas, listo para compartir.

La app muestra los números; la decisión de compensar es del equipo clínico.

## Gráficos

<p align="center">
<img src="capturas/curva-bed.png" width="48%" alt="Curva de BED tumoral acumulada con la parada sombreada">
<img src="capturas/calendario.png" width="48%" alt="Calendario con sesiones dadas, parada, pendientes y adicionales">
</p>

## Instalación

1. En su celular Android, descargue [`compensacion-rt-publica.apk`](https://github.com/zeka721/Trabajos-publicos/releases/download/compensacion-rt-v1.6.2/compensacion-rt-publica.apk).
2. Ábralo y, si Android lo pide, permita instalar aplicaciones de esa fuente.
3. Pulse **Instalar**.

## Uso

1. **Datos:** tumor, dosis total, número de sesiones, fechas de la parada y órganos de riesgo.
2. **Panel:** compare los tres métodos, la curva de BED y el calendario.
3. **Estudio:** pruebe otras pautas después de la parada.
4. **Informe:** complete los datos y genere el PDF.

## Cómo calcula

```
BED  = Σ d·DMF·(1 + d·DMF·(1 + Hm)/(α/β)) − pérdida por repoblación
EQD2 = BED / (1 + 2/(α/β))
```

| Método | Pérdida por repoblación |
|---|---|
| Albireo | k · T, desde el primer día |
| RCR 2019 | K · máx(0, T − Tk), con K = 0,9 Gy/día y Tk = 28 días (mama y próstata: sin factor de tiempo) |
| Actualizado | k · máx(0, T − Tk), con parámetros propios de cada tumor |

Los parámetros de cada tejido se consultan en la app, en **Información y créditos**.

## Privacidad

La app no pide permiso de Internet. Los datos que escribe, la lista de médicos,
el logo y las firmas se guardan en su celular; el PDF solo sale cuando usted lo
comparte. Las capturas de esta página usan datos ficticios.

## Aviso

Herramienta de apoyo. No sustituye el criterio clínico del radioncólogo ni del
físico médico. Los parámetros radiobiológicos tienen gran incertidumbre: verifique
todo resultado de forma independiente antes de usarlo.

Implementación propia a partir de modelos publicados. No está afiliada a los
autores de Albireo Target ni al Royal College of Radiologists.

## Autor

**José Vidal Valladolid Salazar** · idea, diseño y desarrollo.

¿Encontró un error o tiene una sugerencia? Abra un [issue](https://github.com/zeka721/Trabajos-publicos/issues), sin incluir datos de pacientes.
Si la app le resulta útil, deje una ⭐ en el repositorio.

## Licencia

Uso gratuito, código no publicado. Vea [LICENSE](LICENSE).

---

**English:** Compensación RT is a free, offline Android app (Spanish interface) for studying unplanned gaps in external-beam radiotherapy. It compares tumour BED under three repopulation methods, lets you test schedules after the gap, and exports a PDF report. Decision support only; it does not replace clinical judgement.
