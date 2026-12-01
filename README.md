# Instructivos del mercado de capitales argentino

Índice de **fuentes públicas** para buscar rápido: A3 / MAE, Caja de Valores, BYMA, Argentina Clearing y BCRA. Son páginas, PDF y comunicados que esas entidades ya publican. Acá no hay información de ningún banco ni de ninguna operación interna.

Para buscar, usá Ctrl+F o la búsqueda de GitHub en este repo. Cada fila tiene las palabras clave, qué es el documento, el link y el dato útil.

Chequeo de links: 2026-12-01 (hora de Buenos Aires). Los que dicen PDF se abrieron como PDF. El de márgenes de A3 a veces tarda o muestra una página de espera.

## A3 / MAE (repos, ruedas, liquidación)

| Buscar | Qué es | Link | Dato útil |
|---|---|---|---|
| REPX, overnight, repo overnight | A3, "Nuevas soluciones para gestión de liquidez", 24/07/2025 | [PDF A3 gestión de liquidez](https://wordpress-827927-5195671.cloudwaysapps.com/wp-content/uploads/2025/07/nuevas-solucioness-para-gestion-de-liquidez-v24jul2025.pdf) | REPX = REPO Overnight. Solo entidades financieras. Se negocia el día 0 de 12:00 a 17:30; compensación A3 de 17:30 a 19:30 (T0). Vence el día 1, ventana de 10:30 a 11:00. |
| REPI | Mismo PDF | idem | Repo intradiario con liquidación inmediata. De 9:30 a 10:30 liquida solo por A3; de 10:30 a 17:30, entre entidades. |
| REPN | Mismo PDF | idem | Repo intradiario con liquidación diferida, desde el 25/07/2025. Se negocia en T0 y se liquida el día "n" que pacten. |
| REPO, CALL, caución | Mismo PDF, lámina 3 (ventanas) | idem | REPO: se negocia de 10:00 a 17:30 el día 0; puede liquidar T0 o T1. CALL de 10:00 a 19:00, entre partes. Caución de 10:00 a 17:00. |
| REPG, márgenes, CCP, TIVA, SIMU | A3, márgenes de la rueda de Títulos Valores con contraparte central, vigencia 01/06/2026 | [PDF márgenes A3 junio 2026](https://wordpress-827927-5195671.cloudwaysapps.com/wp-content/uploads/2025/02/Margenes-A3-Junio-2026.pdf) | REPG está en la rueda garantizada. Márgenes del 2,5% al 20%, según el activo. |
| Repo, caución, producto | A3, página Tasas | [A3 Tasas](https://a3mercados.com.ar/productos/spot/tasas) | Qué es un repo y una caución en A3. |
| Reglamentos, circulares, comunicados A3 | A3, Normativa y regulación | [A3 Normativa](https://a3mercados.com.ar/normativa-y-regulacion) | Dónde buscar los avisos vigentes. |
| Ruedas MAE (página vieja) | MAE, descripción de ruedas | [MAE ruedas](https://servicios.mae.com.ar/mercados/ruedas.aspx) | Lista REPO, REPD, READ y REPV. No tiene REPX, REPN ni REPG: está desactualizada. El MAE hoy opera dentro de A3. |

Lámina 3 del PDF de A3 del 24/07/2025. Celeste es negociación A3, gris es compensación A3 y naranja es liquidación entre partes. REPO, REPX, REPI, REPN y CALL son solo para entidades financieras.

![Ventanas de negociación y liquidación A3, 24/07/2025](img/a3-ventanas-negociacion-liquidacion-2025-07.png)

## Caja de Valores (FCI, ACDI, SISTACO)

| Buscar | Qué es | Link | Dato útil |
|---|---|---|---|
| ACDI, subcuenta N°3, instrucción de recepción, suscripción, cuotapartes | Reglamento operativo de CV para ACDI, RO-42002.04 | [PDF reglamento CV ACDI](https://cajadevalores.com.ar/uploads/1_RO-42002.04%20Reglamento%20Operativo%20para%20ACDI%20titulares%20de%20cuentas%20Depositante%20en%20CVSA.pdf) | La depositaria instruye la acreditación y el ACDI la valida. CV acredita las cuotapartes en la subcuenta operativa N°3 del ACDI, y el ACDI las redistribuye desde ahí. |
| SISTACO FCI | Formulario CV F-55911.02 | [PDF formulario CV F-55911.02](https://cajadevalores.com.ar/img/Formularios/F-55911.02.pdf) | Nombra "SISTACO FCI" como una aplicación de usuarios ACDI. |

## BYMA

| Buscar | Qué es | Link | Dato útil |
|---|---|---|---|
| SISTACO, agentes | BYMA, Negociación y Registro | [BYMA Negociación y Registro](https://www.byma.com.ar/servicios/negociacion-y-registro) | SISTACO = Sistema de Comunicación de Agentes (para ACVN). |
| BYMA Fondos, traspaso a CV | Comunicado BYMA 18918, 30/01/2026 | [BYMA Com. 18918](https://www.byma.com.ar/comunicados/comunicdo-18918) | El título es "Traspaso de BYMA Fondos a Caja de Valores". |
| BYMA Fondos | Página del producto | [BYMA Fondos](https://www.byma.com.ar/productos/productos-financieros/byma-fondos) | |
| Caución, colocador, tomador | BYMA, Caución | [BYMA Caución](https://www.byma.com.ar/productos/productos-financieros/caucion) | El colocador presta los fondos y recibe la garantía. |

## Argentina Clearing / Anywhere

| Buscar | Qué es | Link | Dato útil |
|---|---|---|---|
| Anywhere, CCyL, Compensación MTM, saldo deudor | Instructivo de Liquidación, 26/02/2026 | [PDF Instructivo AC 2026](https://argentinaclearing.com.ar/wp-content/uploads/2022/03/Instructivo-de-Liquidacion-2026-02-25-1.pdf) | Anywhere Portfolio (AP5). CCyL = cuenta de compensación y liquidación. En este texto, "Compensación MTM" es mover saldos entre A3/MAEClear y Argentina Clearing. |
| 22300, D13, D20, GC0 | Instructivo de Liquidación, 08/01/2025, Anexo II | [PDF Instructivo AC 2025](https://argentinaclearing.com.ar/wp-content/uploads/2022/03/Instructivo-de-Liquidacion-2025-01-08.pdf) | La cuenta BCRA 22300, en pesos, se usa para pagar la CCyL. En el instructivo de 2026 esa tabla no se ve; hay que reconfirmar si sigue vigente. |

## BCRA (CGA, CRYL, MEP, pases)

| Buscar | Qué es | Link | Dato útil |
|---|---|---|---|
| CGA, AAAAMMDD, 01, 60, nominales0000 | Comunicación B 10738 | [PDF BCRA B 10738](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/B10738.pdf) | Formato del archivo CGA. La fecha va AAAAMMDD. **01** es cartera propia y **60** es efectivo mínimo. |
| CRYL | Texto ordenado de CRYL | [PDF TO CRYL](https://www.bcra.gob.ar/archivos/Pdfs/Texord/t-cryl.pdf) | |
| MEP, GC2, PF1, PF2, D20 | Texto ordenado de MEP | [PDF TO MEP](https://www.bcra.gob.ar/archivos/Pdfs/texord/texcomp/A8343n-mep.pdf) | **GC2** rescates de FCI; **PF1** y **PF2** plazo fijo; **D20** cancelación de saldo deudor en mercado de capitales. |
| Pase activo BCRA | Comunicación B 13032 | [PDF BCRA B 13032](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/B13032.pdf) | En la jerga del BCRA, el pase activo es el que el BCRA le ofrece a la entidad: le presta pesos. |

## Cómo se actualiza

Cuando aparezca un instructivo público nuevo, se agrega una fila con las palabras para buscarlo, qué es, el link y el dato útil. Si un link se cae, se marca y se busca el vigente en la web oficial: [A3](https://a3mercados.com.ar), [Caja de Valores](https://cajadevalores.com.ar), [BYMA](https://www.byma.com.ar), [Argentina Clearing](https://argentinaclearing.com.ar) o [BCRA](https://www.bcra.gob.ar).
