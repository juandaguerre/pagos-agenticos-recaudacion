# Pagos agénticos para recaudación: mapa de fuentes

> **En construcción.** Este mapa se sigue ampliando y acompaña un trabajo que todavía estoy escribiendo. Si ves un error o falta una fuente, avisame.

Normas, datos, estándares y antecedentes públicos para pensar cómo un agente de IA podría pagar facturas e impuestos sobre las transferencias inmediatas de Argentina (Transferencias 3.0), con la mirada puesta en quien cobra. Sirve también para leer el caso de Pix en Brasil.

Mantenido por Juan Daguerre. Las contribuciones son bienvenidas, vengan de quien vengan: ver [Cómo contribuir](CONTRIBUTING.md).

## Por qué este mapa

Buena parte de lo que se publica sobre comercio agéntico mira al agente que compra: el checkout, el descubrimiento, la tarjeta tokenizada. Este mapa mira del otro lado, a la empresa de servicios, al municipio o al organismo que tiene que cobrar todos los meses y después identificar cada pago.

La tesis que lo ordena es corta: las transferencias inmediatas pueden sumarse a la tarjeta como riel para esos cobros, no reemplazarla. No encontré en fuentes públicas casos en producción sobre cuentas en Argentina, así que lo que sigue son normas, datos y antecedentes, no casos de éxito.

Este repositorio acompaña un trabajo más largo que estoy escribiendo. Acá van solo las fuentes.

## La pregunta

Argentina ya mueve millones de transferencias inmediatas por mes entre cuentas identificadas por CBU o CVU. Lo que no está resuelto es qué pasa cuando el que ordena el pago no es una persona sino un software al que el titular le dio permiso. El trabajo que acompaña este mapa encara una sola pregunta:

> ¿Puede Argentina aprovechar su infraestructura de pagos inmediatos interoperables para desarrollar un modelo de pagos agénticos bajo autoridad delegada, y qué capacidades tecnológicas, regulatorias y comerciales necesitaría incorporar para hacerlo viable?

La respuesta va en ese trabajo. Acá quedan las fuentes.

## Glosario

Las siglas se cruzan bastante. En este mapa:

- **Transferencias 3.0** - Nombre con el que el BCRA y el mercado identifican el ecosistema de pagos con transferencias inmediatas reglamentado desde 2020.
- **Push** - Transferencia que ordena quien paga.
- **Pull** - Transferencia que inicia quien cobra, con consentimiento previo de quien paga.
- **PCT** - Pago con Transferencia: pago a un comercio con transferencia inmediata, casi siempre iniciado con QR.
- **CCT** - Cobro con Transferencia: modalidad de cobro recurrente sobre transferencias inmediatas, creada por la Comunicación "A" 8406 de 2026. En la "A" 7175, de 2020, la misma sigla nombra la "Compra con Transferencia", un tipo de pago con transferencia.
- **DEBIN** - Débito inmediato, en sus variantes ocasional, recurrente y programado.
- **Débito directo** - Débito en una cuenta identificada por su CBU, que se cursa a través de las cámaras con la adhesión del titular.
- **CBU / CVU** - Clave Bancaria Uniforme (cuentas en bancos) y Clave Virtual Uniforme (cuentas de pago en proveedores no bancarios).
- **PSP / PSPCP** - Proveedores de servicios de pago, y los que además ofrecen cuentas de pago.
- **PSI** - Proveedor que inicia pagos a pedido del cliente, según el texto ordenado de PSP.
- **IEP** - Interfaz Estandarizada de Pagos, prevista en la Comunicación "A" 8508 para que interoperen los esquemas de transferencias inmediatas.
- **CIMPRA** - Comisión Interbancaria para Medios de Pago de la República Argentina.
- **ARCA** - Agencia de Recaudación y Control Aduanero, ex AFIP.
- **Pix Automático** - Modalidad del Pix brasileño para pagos recurrentes con una autorización previa de quien paga.
- **MED** - Mecanismo Especial de Devolución del Pix.
- **VRP / cVRP** - Pagos recurrentes variables del Reino Unido; la "c" es la versión comercial, para pagar a empresas.
- **AP2** - Agent Payments Protocol, protocolo abierto que publicó Google y que en 2026 pasó a la FIDO Alliance.
- **Mandato** - Permiso que da el titular para que un agente pague en su nombre dentro de límites que él fija.

## Cómo está ordenado

El mapa va de abajo hacia arriba. Primero el riel y sus reglas, que deciden qué se puede hacer. Después lo que ya hicieron otros países con rieles parecidos. Arriba, los protocolos que le dan a un agente un permiso para pagar. Al costado, lo que necesita el que cobra para saber qué le pagaron.

## Contenido

- [Cronología normativa](#cronología-normativa)
- [Argentina: normas](#argentina-normas)
- [Argentina: datos](#argentina-datos)
- [Brasil: Pix y Pix Automático](#brasil-pix-y-pix-automático)
- [Reino Unido: pagos recurrentes variables](#reino-unido-pagos-recurrentes-variables)
- [Protocolos y mandatos](#protocolos-y-mandatos)
- [Pilotos y anuncios](#pilotos-y-anuncios)
- [Factura y conciliación](#factura-y-conciliación)
- [Riesgos y seguridad](#riesgos-y-seguridad)
- [Investigación](#investigación)
- [Cómo se arma este mapa](#cómo-se-arma-este-mapa)
- [Fuera de alcance](#fuera-de-alcance)

## Cronología normativa

Las normas del BCRA y del Banco Central do Brasil que más pesan para este tema, en orden. Los votos del BCB son la propuesta que da origen a una resolución.

| Fecha | Organismo | Norma | Qué hace |
|---|---|---|---|
| 19/02/2020 | BCRA | ["A" 6909](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A6909.pdf) | Prohíbe cobrar préstamos con débito directo y con DEBIN recurrente. |
| 26/03/2020 | CMN (Brasil) | [Resolución 4.790](https://normativos.bcb.gov.br/Lists/Normativos/Attachments/50957/Res_4790_v6_L.pdf) | Reglas para autorizar y cancelar débitos automáticos en cuentas. |
| 12/08/2020 | BCB | [Resolución BCB n.º 1](https://www.bcb.gov.br/content/estabilidadefinanceira/pix/Pix_Regulation/Resolution_BCB_1.pdf) | Reglamento del Pix. |
| 30/10/2020 | BCRA | ["A" 7153](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A7153.pdf) | Crea Transferencias 3.0, con vigencia desde el 07/12/2020 y fecha límite el 29/11/2021 para completar la implementación. Ya pide que los esquemas de transferencias inmediatas interoperen entre sí. |
| 05/12/2020 | BCRA | ["A" 7175](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A7175.pdf) | Publica los textos ordenados de transferencias actualizados con la "A" 7153. Pide que la transferencia inmediata esté disponible, como mínimo, por cajero, banca móvil y home banking. |
| 16/11/2021 | BCRA | ["A" 7400](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A7400.pdf) | Vuelve a pedir que cada esquema de transferencias inmediatas interopere con los demás, como ya decía la "A" 7153. Los sistemas tienen que poder leer el QR de cualquier solicitud de pago. |
| 25/11/2021 | BCRA | ["A" 7409](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A7409.pdf) | Fija en 25 segundos, hasta el 01/03/2022, el tiempo máximo de acreditación de los pagos con transferencia que necesitan interoperar entre esquemas. Pide a cada esquema herramientas contra el fraude y a los administradores, un plan para un repositorio unificado de transacciones. |
| 24/02/2022 | BCRA | ["A" 7462](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A7462.pdf) | Define la billetera digital y crea el registro de billeteras digitales interoperables. Los QR de pago con transferencia tienen que poder leerse desde todas. |
| 24/02/2022 | BCRA | ["A" 7463](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A7463.pdf) | Medidas contra el fraude en transferencias: consentimiento del cliente al vincular una cuenta a una billetera, control de que siga vigente antes de cada pago, límites y desvinculación rápida. |
| 19/05/2022 | BCRA | ["A" 7514](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A7514.pdf) | Obliga a habilitar las transferencias pull. La autorización puede darse una sola vez al vincular la cuenta, salvo para cobrar préstamos. Tenía que estar operativa al 30/09/2022. |
| 18/05/2023 | BCRA | ["A" 7769](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A7769.pdf) | Pide inscribirse como proveedor de servicios de pago para hacer aceptación, adquirencia o agregación. Las terminales tienen que aceptar pago con transferencia en el mismo QR. |
| 14/09/2023 | BCRA | ["A" 7841](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A7841.pdf) | Saca el fondeo de cuentas propias del DEBIN recurrente y lo pasa a la transferencia pull. |
| 30/11/2023 | BCRA | ["A" 7905](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A7905.pdf) | Posterga los plazos de esa migración. |
| 11/01/2024 | BCRA | ["A" 7942](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A7942.pdf) | Los vuelve a postergar, hasta el 30/04/2024. |
| 30/04/2024 | BCRA | ["A" 7996](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A7996.pdf) | Fija las reglas de la transferencia pull para fondear cuentas propias. |
| 17/07/2024 | BCB | [Voto 113/2024](https://normativos.bcb.gov.br/Votos/BCB/2024113/Voto_do_BC_113_2024.pdf) | Propone las reglas del Pix Automático. |
| 01/08/2024 | BCB | [Voto 121/2024](https://normativos.bcb.gov.br/Votos/BCB/2024121/Voto_do_BC_121_2024.pdf) | Propone que las instituciones de Open Finance ofrezcan iniciación de pagos sin redireccionamiento. |
| 25/09/2025 | CMN (Brasil) | Resolución 5.251, incorporada al [texto de la 4.790](https://normativos.bcb.gov.br/Lists/Normativos/Attachments/50957/Res_4790_v6_L.pdf) | Desde el 13/10/2025, los débitos automáticos a favor de personas jurídicas se autorizan con las reglas del Pix Automático. |
| 12/02/2026 | BCRA | ["A" 8399](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A8399.pdf) | Actualiza el texto ordenado de transferencias. |
| 02/03/2026 | BCRA | ["A" 8406](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A8406.pdf) | Crea el Cobro con Transferencia como única modalidad de transferencias inmediatas para cobros recurrentes. Para préstamos rige desde el 31/08/2026; para otros cobros, el BCRA va a comunicar la fecha. |
| 03/09/2026 | BCRA | ["A" 8473](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A8473.pdf) | Crea un puntaje de riesgo de fraude por persona para los proveedores de cuentas. |
| 05/11/2026 | BCRA | ["A" 8508](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A8508.pdf) | Obliga a los esquemas de transferencias inmediatas a interoperar, push y pull, desde el 06/04/2027. La IEP la va a especificar el BCRA después de una consulta en la CIMPRA. |

## Argentina: normas

### Textos ordenados del BCRA

- [Transferencias - Normas complementarias](https://www.bcra.gob.ar/archivos/Pdfs/Texord/t-snp-tr-nc.pdf) - Push, pull, pago con transferencia, consentimiento del pull e IEP. Es la norma central de Transferencias 3.0.
- [Débito inmediato (DEBIN)](https://www.bcra.gob.ar/archivos/Pdfs/Texord/t-snp-debin.pdf) - DEBIN ocasional, recurrente y programado, y el plazo para desconocer un débito.
- [Débitos directos](https://www.bcra.gob.ar/archivos/Pdfs/Texord/t-snp-dd.pdf) - Débito por CBU: autorización del titular, aviso previo del importe y reversión a pedido del cliente.
- [Proveedores de servicios de pago](https://www.bcra.gob.ar/archivos/Pdfs/Texord/t-snp-psp.pdf) - Registro de PSP, cuentas de pago, aceptación e iniciación de pagos.
- [Protección de los usuarios de servicios financieros](https://www.bcra.gob.ar/archivos/Pdfs/Texord/t-pusf.pdf) - Consentimiento, revocación y botón de baja.

### Comunicaciones

- ["A" 6909 (19/02/2020)](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A6909.pdf) - Prohíbe cobrar préstamos con débito directo y con DEBIN recurrente. El BCRA la explicó en [esta noticia](https://www.bcra.gob.ar/noticias/mas-proteccion-para-los-usuarios-de-debitos-en-cuenta/).
- ["A" 7153 (30/10/2020)](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A7153.pdf) - Actualiza las normas de transferencias, transferencias inmediatas y PSP.
- ["A" 7841 (14/09/2023)](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A7841.pdf) - Lleva el fondeo de cuentas propias del DEBIN recurrente a la transferencia pull.
- ["A" 7905 (30/11/2023)](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A7905.pdf) y ["A" 7942 (11/01/2024)](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A7942.pdf) - Postergan los plazos de esa migración. La [noticia del BCRA del 30/11/2023](https://www.bcra.gob.ar/noticias/las-personas-que-usan-debin-para-fondear-cuentas-vinculadas-podran-seguir-haciendolo-hasta-1o-de-marzo-de-2024/) cuenta el calendario.
- ["A" 7996 (30/04/2024)](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A7996.pdf) - Reglas de la transferencia pull para fondear cuentas propias.
- ["A" 8399 (12/02/2026)](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A8399.pdf) - Actualiza el texto ordenado de transferencias.
- ["A" 8406 (02/03/2026)](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A8406.pdf) - Crea el Cobro con Transferencia.
- ["A" 8473 (03/09/2026)](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A8473.pdf) - Prevención del fraude: puntaje de riesgo por persona para los proveedores de cuentas.
- ["A" 8508 (05/11/2026)](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A8508.pdf) - Interoperabilidad entre esquemas de transferencias inmediatas e IEP.

### Documentos técnicos

- [Transferencias 3.0: transferencias inmediatas pull, consentimiento](https://www.bcra.gob.ar/archivos/Pdfs/Medios_pago/T3.0-Pull-Consentimiento.pdf) - Documento de la CIMPRA (versión 2023) que especifica cómo se da y se revoca el consentimiento del pull.

### Otras normas

- [Ley 25.326 de Protección de los Datos Personales](https://www.argentina.gob.ar/normativa/nacional/64790/texto) - Consentimiento para tratar datos personales. Es el texto original; conviene revisar sus modificaciones.

## Argentina: datos

- [Informe de Pagos Minoristas](https://www.bcra.gob.ar/informe-de-pagos-minoristas/) - Serie mensual del BCRA con transferencias push, pull y pagos con transferencia. El [listado de informes](https://www.bcra.gob.ar/listado-informe-de-pagos-minoristas/) tiene los números anteriores.
- [Informe de Pagos Minoristas, octubre de 2026](https://www.bcra.gob.ar/archivos/Pdfs/PublicacionesEstadisticas/informes/informe-mensual-pagos-minoristas-2026-10.pdf) - Último informe mensual consultado para este mapa.
- [Informe de Pagos Minoristas, anual 2025](https://www.bcra.gob.ar/archivos/Pdfs/PublicacionesEstadisticas/informes/informe_anual_pagos_minoristas_2025.pdf) - El año completo, con notas metodológicas.

## Brasil: Pix y Pix Automático

- [Resolución BCB n.º 1 (12/08/2020)](https://www.bcb.gov.br/content/estabilidadefinanceira/pix/Pix_Regulation/Resolution_BCB_1.pdf) - Reglamento del Pix, en la traducción al inglés que publica el Banco Central do Brasil.
- [Guía de implementación de Pix Automático, v1.3](https://www.bcb.gov.br/content/estabilidadefinanceira/pix/automatico/guia_pix_automatico.pdf) - Autorización, agendamiento, liquidación y QR del Pix Automático.
- [Voto 113/2024 del BCB (17/07/2024)](https://normativos.bcb.gov.br/Votos/BCB/2024113/Voto_do_BC_113_2024.pdf) - Propuesta de reglas del Pix Automático.
- [Resolución CMN n.º 4.790, texto compilado](https://normativos.bcb.gov.br/Lists/Normativos/Attachments/50957/Res_4790_v6_L.pdf) - Autorización y revocación de débitos automáticos, con los cambios vigentes desde el 13/10/2025.
- [Voto 121/2024 del BCB (01/08/2024)](https://normativos.bcb.gov.br/Votos/BCB/2024121/Voto_do_BC_121_2024.pdf) - Propuesta para que las instituciones de Open Finance ofrezcan iniciación de pagos sin redireccionamiento.
- [Relatório de Gestão do Pix 2023-2025](https://www.bcb.gov.br/content/estabilidadefinanceira/pix/relatorio_de_gestao_pix/relatorio_gestao_pix_2026.pdf) - Informe del BCB con la evolución del Pix, sus productos y estadísticas.
- [Guía de devoluciones y del MED, v4.4](https://www.bcb.gov.br/content/estabilidadefinanceira/pix/Guia_MED.pdf) - Procedimientos de devolución del Pix, incluido el Pix Automático.
- [Pix Automático en Open Finance Brasil](https://openfinancebrasil.atlassian.net/wiki/spaces/OF/pages/628457473/Pix%20Autom%20tico) - Guía técnica de consentimientos, para la versión 2.1.0 y anteriores.

## Reino Unido: pagos recurrentes variables

- [VRP y cVRP, Open Banking Limited](https://www.openbanking.org.uk/variable-recurring-payments-vrps-cvrps/) - Qué son los pagos recurrentes variables, entre cuentas propias y a empresas.
- [Next steps for commercial variable recurring payments (24/07/2025)](https://www.openbanking.org.uk/insights/next-steps-for-commercial-variable-recurring-payments/) - Respuestas a las consultas sobre el acuerdo multilateral y el modelo comercial.
- [The commercial model for VRP, Wave 1 (09/04/2025)](https://www.openbanking.org.uk/wp-content/uploads/The-commercial-model-for-cVRP-Wave-1.pdf) - Estudio de Frontier Economics para Open Banking Limited.
- [Declaración de la FCA sobre el lanzamiento de UKPI (02/06/2026)](https://www.fca.org.uk/news/statements/open-banking-launch-uk-payments-initiative-scheme) - El regulador sobre el esquema que pone en marcha los cVRP.
- [UK Payments Initiative](https://www.ukpaymentsinitiative.co.uk/) - Sitio del esquema.

## Protocolos y mandatos

- [AP2, repositorio](https://github.com/google-agentic-commerce/AP2) - Código y documentación del protocolo, con licencia Apache 2.0. La versión 0.2.0 es de abril de 2026.
- [AP2, especificación](https://github.com/google-agentic-commerce/AP2/blob/main/docs/ap2/specification.md) - Roles y mandatos. Está en la rama principal y puede cambiar: conviene anotar la fecha de consulta.
- [AP2, sitio de documentación](https://ap2-protocol.org/) - La misma documentación, en formato web.
- [Google dona AP2 a la FIDO Alliance (28/04/2026)](https://blog.google/products-and-platforms/platforms/google-pay/agent-payments-protocol-fido-alliance/) - Anuncio de Google, junto con la publicación de la versión 0.2.
- [FIDO Alliance: estándares para interacciones con agentes de IA (28/04/2026)](https://fidoalliance.org/fido-alliance-to-develop-standards-for-trusted-ai-agent-interactions/) - El anuncio de FIDO, que suma AP2 y Verifiable Intent a sus grupos de trabajo.
- [RFC 9396, OAuth 2.0 Rich Authorization Requests (mayo de 2023)](https://www.rfc-editor.org/rfc/rfc9396) - Estándar de la IETF para pedir permisos detallados, por ejemplo un monto a un destinatario.
- [Visa Intelligent Commerce](https://www.visa.com/en-us/solutions/intelligent-commerce) - Página del producto de Visa para pagos de agentes.
- [Mastercard Agent Pay](https://www.mastercard.com/us/en/business/artificial-intelligence/mastercard-agent-pay.html) - Página del producto de Mastercard para pagos de agentes.

## Pilotos y anuncios

Lo que cada empresa dice de su propio caso. La columna de estado copia lo que declara el comunicado; ninguno publica volúmenes.

| Fecha | Quién | País | Medio de pago, según el comunicado | Estado declarado | Fuente |
|---|---|---|---|---|---|
| 11/03/2026 | Banco do Brasil y Visa | Brasil | Tarjeta Visa del banco, tokenizada | Primera transacción en "ambiente de produção controlado" | [Visa Brasil](https://www.visa.com.br/sobre-a-visa/noticias-visa/nova-sala-de-imprensa/bb-visa-primeira-transacao-agentica-brasil.html) |
| 12/03/2026 | Santander y Visa | Argentina, Brasil, Chile, México y Uruguay | No lo dice | "Primer piloto controlado" | [Santander](https://www.santander.com/es/sala-de-comunicacion/notas-de-prensa/2026/03/santander-y-visa-completan-en-latinoamerica-los-primeros-pagos-gestionados-integramente-por-agentes-de-ia) |
| 24/03/2026 | Mastercard y bancos de la región | América Latina y el Caribe | Tarjetas de débito y crédito Mastercard | Transacciones reales "in controlled environments" | [Mastercard](https://www.mastercard.com/news/latin-america/en/newsroom/press-releases/pr-en/2026/march/mastercard-advances-agentic-payments-in-latin-america-and-the-caribbean-with-live-transactions-completed-across-the-region) |
| 19/05/2026 | Iniciador | Brasil | Pix iniciado por Open Finance | Pagos agénticos en producción, según el anuncio | [Iniciador](https://iniciador.com.br/en/conteudos/iniciador-anuncia-pagamentos-agenticos-full-stack-ai-toolkit) |
| 06/2026 | Getnet, Mastercard y Neivor | México | Tarjeta, con Mastercard Agent Pay | Primera operación doméstica, disponible al inicio para empresas con agentes propios | [Mastercard](https://www.mastercard.com/news/latin-america/es/sala-de-prensa/comunicados-de-prensa/pr-es/2026/junio/getnet-mastercard-y-neivor-realizan-en-mexico-la-primera-operacion-de-comercio-agentico) |
| 20/10/2026 | Visa, BILL y Billtrust | No lo dice | Tarjeta, con credenciales tokenizadas, para pagar facturas entre empresas | Piloto "currently live" | [Visa](https://corporate.visa.com/en/sites/visa-perspectives/newsroom/visa-bill-billtrust-launch-pilot.html) |

## Factura y conciliación

Lo que necesita el que cobra para saber a qué deuda corresponde cada pago.

- [Catálogo de servicios web de ARCA](https://www.arca.gob.ar/ws/documentacion/catalogo.asp) - Incluye la constatación de comprobantes (WSCDCV1) y la generación de VEP.
- [Manual de constatación de comprobantes, v0.4 (01/12/2025)](https://www.afip.gob.ar/ws/WSCDCV1/WSCDC-manual-desarrollador-v4.pdf) - Cómo verificar contra ARCA que un comprobante está autorizado.
- [Respuesta del Merchant Advisory Group a la consulta de HM Treasury (06/10/2026)](https://www.merchantadvisorygroup.org/docs/default-source/international-docs/mag_hmt_modernising_payment_services_consultation_response.pdf) - Una asociación de comercios pide dos cosas por separado. Que el mensaje de pago diga que lo inició un agente, con la identidad o la credencial del agente y de su mandante. Y, para los pagos por banca abierta, que la referencia del comercio se conserve sin cambios desde la iniciación hasta la liquidación.

## Riesgos y seguridad

- [OWASP LLM01:2025, Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) - Entradas que cambian lo que hace el modelo, incluso sin que una persona las vea.
- [OWASP LLM06:2025, Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) - Acciones dañinas por exceso de funciones, de permisos o de autonomía.

## Investigación

- [How Agentic AI Will Reshape Payments (FMI, abril de 2026)](https://www.imf.org/-/media/files/publications/imf-notes/2026/english/insea2026004.pdf) - Sonja Davidovic y Hervé Tourpe. Separa la decisión del agente de la autorización y la liquidación.
- [Zero-Trust Runtime Verification for Agentic Payment Protocols (arXiv, 06/02/2026)](https://arxiv.org/abs/2602.06345) - Lan, Kaul, Jones y Westrum. Fallas de repetición y de contexto en AP2, y cómo verificarlas al ejecutar.
- [Authority-Inference Separation in Agentic Finance (arXiv, 31/08/2026)](https://arxiv.org/abs/2608.30519) - Gong, Samawi y Medda. El agente propone y una capa independiente verifica mandato y política antes de ejecutar.

## Cómo se arma este mapa

- Cada enlace va a la fuente primaria: el regulador, el estándar o la empresa que habla de su propio caso. La prensa entra solo si no hay otra fuente.
- Cada enlace se abrió antes de entrar, y las fechas son las del documento.
- Anuncio, piloto y producción son cosas distintas. Se dice lo que declara cada fuente, con sus palabras.
- Ninguna empresa se recomienda por sobre otra.
- No hay opiniones sobre precios ni aranceles.

## Fuera de alcance

- Pagos con cripto y stablecoins, y protocolos de cobro por uso de APIs. Resuelven otro problema.
- Pagos transfronterizos y cambio de moneda.
- Protocolos pensados para el checkout de una compra, salvo que toquen el mandato o el riel.

## Contribuir

Las sugerencias entran por pull request. Las reglas están en [CONTRIBUTING.md](CONTRIBUTING.md).

## Licencia

[CC BY 4.0](LICENSE.md). Podés copiar y adaptar este mapa citando la fuente.
