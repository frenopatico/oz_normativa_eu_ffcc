# Informe de Cambios en Normativa Ferroviaria UE — 2027-01-01

## Resumen

- **Período**: 2026-03-07T19:37:21.700296+00:00 → 2027-01-01T17:01:10.117993+00:00
- **Total documentos (anterior)**: 37
- **Total documentos (actual)**: 37

## Revisión y novedades verificadas

La comparación se realiza contra el baseline de `main`, fechado el **7 de marzo de 2026**, no exclusivamente contra la semana anterior. Los informes de PRs anteriores pendientes de integración no forman parte de esta referencia.

Se detectan **3 recursos únicos nuevos respecto al baseline**, representados por **4 enlaces añadidos** porque ERA enlaza dos veces el mismo Reglamento (UE) 2026/693 en la página CCS. El inventario pasa de **88 a 91 ocurrencias de recursos**; estos recuentos no equivalen a documentos jurídicos distintos.

### ETI de control-mando y señalización (CCS)

- **[Reglamento de Ejecución (UE) 2026/693](https://eur-lex.europa.eu/eli/reg_impl/2026/693/oj/eng)**, de 19 de marzo de 2026, publicado en el DOUE el **15 de abril de 2026**. Modifica el Reglamento de Ejecución (UE) 2023/1695; no lo deroga. Su artículo 3 establece la entrada en vigor a los veinte días de su publicación, el **5 de mayo de 2026**.
- Introduce procedimientos de ensayo para **ETCS Baseline 4 y ATO Baseline 1**, especificaciones reducidas para las versiones de sistema **2.1 y 2.2**, ajustes de las medidas transitorias y disposiciones sobre compatibilidad del sistema radio. Sustituye íntegramente los anexos I y II del Reglamento 2023/1695.
- El artículo 2 indica que estos cambios no requieren una nueva notificación de los organismos de evaluación de la conformidad ya notificados conforme a las versiones indicadas de la ETI CCS.
- ERA incorpora también el recurso **[INFORMATIVE. Changes to Annex I](https://www.era.europa.eu/sites/default/files/2026-04/compare%20ccs%20tsi%20amendment.pdf)**. Es material informativo, no una disposición normativa independiente; en esta revisión se ha confirmado su enlace en ERA, no se ha analizado el contenido del PDF.
- Fuente de contraste: [página CCS de ERA](https://www.era.europa.eu/domains/technical-specifications-interoperability/control-command-and-signalling-tsi_en).

### Seguridad en túneles ferroviarios (SRT)

- ERA enlaza el **[Reglamento de Ejecución (UE) 2024/191](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R0191)**, de 8 de enero de 2024, publicado en el DOUE el **9 de enero de 2024**. Corrige la definición de túnel ferroviario del Reglamento (UE) 1303/2014 en las versiones búlgara, alemana, polaca, portuguesa y eslovena; las demás versiones lingüísticas no se ven afectadas.
- Es una incorporación detectada en los enlaces del catálogo, **no una norma publicada esta semana**. La comparación no permite determinar cuándo añadió ERA ese enlace.
- Fuente de contraste: [página SRT de ERA](https://www.era.europa.eu/domains/technical-specifications-interoperability/safety-railway-tunnels-tsi_en).

## Alcance y limitaciones

- La revisión es **parcial**: se obtuvieron datos de **9 de las 11 páginas TSI configuradas**.
- Las páginas de [telemática de viajeros (TAP)](https://www.era.europa.eu/domains/technical-specifications-interoperability/telematics-applications-passenger-service-tsi_en) y [telemática de mercancías (TAF)](https://www.era.europa.eu/domains/technical-specifications-interoperability/telematics-applications-freight-service-tsi_en) devolvieron **HTTP 403**, también al reintentar. El baseline tampoco contenía recursos de estas dos páginas; no se han contabilizado como retiradas.
- El [listado de documentos de ERA](https://www.era.europa.eu/documents) respondió **HTTP 200**, pero el scraper extrajo **0 documentos**. No puede concluirse que no existan nuevas opiniones, recomendaciones u otras publicaciones.
- Los **37 documentos regulatorios** proceden del catálogo estático del scraper. Sus estados y enmiendas no se contrastan automáticamente con EUR-Lex; por tanto, los ceros del desglose siguiente indican ausencia de diferencias en ese catálogo, **no ausencia verificada de modificaciones normativas**. En particular, la modificación de la ETI CCS confirmada arriba aparece como recurso añadido, no como modificación del documento estático.
- Se han contrastado en ERA los enlaces CCS y SRT y en EUR-Lex los textos de los Reglamentos 2026/693 y 2024/191. No se ha efectuado una revisión exhaustiva independiente de EUR-Lex.
- El baseline actualizado conserva estas limitaciones: su fecha de generación no acredita una verificación completa de vigencia jurídica.

### Desglose de cambios

- Documentos nuevos: **0**
- Documentos derogados: **0**
- Documentos sustituidos: **0**
- Otros cambios de estado: **0**
- Documentos modificados: **0**
- Documentos eliminados del catálogo: **0**
- Recursos TSI añadidos: **4**
- Recursos TSI eliminados: **0**

## 📚 Cambios en Recursos Adicionales de TSIs

### Nuevos recursos (4)
- [Commission Implementing Regulation (EU) 2024/191 correcting language versions o…](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R0191)
  - Fuente: https://www.era.europa.eu/domains/technical-specifications-interoperability/safety-railway-tunnels-tsi_en
- [Commission Implementing Regulation (EU) 2026/693 of 19 March 2026 amending Impl…](https://eur-lex.europa.eu/eli/reg_impl/2026/693/oj/eng)
  - Fuente: https://www.era.europa.eu/domains/technical-specifications-interoperability/control-command-and-signalling-tsi_en
- [INFORMATIVE. Changes to Annex I](https://www.era.europa.eu/sites/default/files/2026-04/compare%20ccs%20tsi%20amendment.pdf)
  - Fuente: https://www.era.europa.eu/domains/technical-specifications-interoperability/control-command-and-signalling-tsi_en
- [Commission Implementing Regulation (EU) 2026/693 of 19 March 2026 amending Impl…](https://eur-lex.europa.eu/eli/reg_impl/2026/693/oj/eng)
  - Fuente: https://www.era.europa.eu/domains/technical-specifications-interoperability/control-command-and-signalling-tsi_en

---
*Informe generado automáticamente el 2027-01-01 17:01 UTC*
*Fuente: [ERA](https://www.era.europa.eu) / [EUR-Lex](https://eur-lex.europa.eu)*