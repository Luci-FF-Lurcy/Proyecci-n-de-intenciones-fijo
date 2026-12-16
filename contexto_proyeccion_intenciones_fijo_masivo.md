# Contexto completo: Proyección de intenciones de renuncia por canal (Fijo Masivo)

## 1. Contexto del negocio

- Operación de telecomunicaciones en Ecuador, área de Retención y Fidelización, segmento **fijo masivo** (Internet fijo / servicios fijos).
- Una **intención** es una solicitud de renuncia (baja) de un servicio. Cada intención corresponde a un servicio único, identificado por `SUBSCRIBER_ID`. Un cliente (`IDENTIFICACION`) puede tener más de un servicio, por lo que puede generar varias intenciones.
- Las intenciones ingresan por cuatro canales: **barra**, **kiosko**, **inbound** e **instantcall**. El foco de la proyección es **kiosko e inbound**. Barra representa muy poco del total y viene cayendo; instantcall ya es prácticamente cero (4 intenciones en dic-26).

## 2. Lógica de ciclos y "mes de impacto" (regla de negocio)

- Cada servicio tiene como atributo individual un **ciclo de facturación** fijo. La renuncia se programa a partir de ese ciclo.
- Las intenciones no se analizan por mes calendario de ingreso, sino por **mes de impacto**: el mes en el que la baja se hace efectiva según el ciclo del servicio.
- Los ciclos se identifican por su periodo de facturación: del 24 al 23, del 26 al 25, del 28 al 27, del 2 al 1, del 4 al 3, del 6 al 5, del 8 al 7, del 11 al 10, del 13 al 12, del 15 al 14, del 17 al 16, del 19 al 18 y del 21 al 20.
- Cada ciclo tiene, para cada mes de impacto, una **ventana de ingreso de aproximadamente 30 días**. Después de la ventana sigue esta secuencia:
  1. **"-" (unos 5 días):** el servicio se inactiva y el cliente deja de percibirlo, pero internamente sigue contándose en el inventario.
  2. **PREDESACTIVADO:** ya no hay vuelta atrás; el servicio se predesactiva para la empresa.
  3. **"+":** baja definitiva. El inventario es una fotografía diaria, así que al día siguiente del "+" esos servicios ya no aparecen.
- Como las ventanas de los distintos ciclos se solapan, **una misma fecha de ingreso puede alimentar dos meses de impacto**. Ejemplo: el 21-jun-2025, los ciclos tardíos (17, 19, 21 y el segundo 24) impactan julio y los primeros ciclos ya impactan agosto.
- La cantidad de ciclos que tiene cada mes de impacto es una **regla de negocio**. Los meses de 31 días suelen tener más ciclos porque hay más días para completar el periodo de predesactivación. Ejemplo: jul-25 tuvo 14 ciclos (el ciclo 24 aparece al inicio y al final) y ago-25 tuvo 13 (empezó en el ciclo 26).
- Las ventanas las define el negocio; no son un cálculo automático por día del mes. El usuario tiene el **calendario de ventanas 2027**, que es necesario para proyectar feb-27.

Ventanas de ingreso de referencia (2025, según el calendario compartido):
- Impacto **jul-25**: las ventanas abren entre el 19-may y el 21-jun. Ciclo 24 del 19-may al 18-jun aprox.; segundo ciclo 24 desde el 21-jun. Bajas efectivas ("+") a lo largo de junio y julio.
- Impacto **ago-25**: las ventanas abren entre el 22-jun y el 21-jul aprox. (primer ciclo: 26).

## 3. Estructura de la base

Archivo: `intenciones desagregado corte 15dic.csv`. Separador `;`, codificación latin1/UTF-8 con BOM (la primera columna puede leerse como `ï»¿fecha`). Tiene 1.234 filas.

| Columna | Significado |
|---|---|
| `fecha` | Fecha de ingreso (formato `19-mar`, sin año; el año está en `año`) |
| `dia`, `mes` | Día y mes numéricos |
| `año` | Año, con formato `2.025` / `2.026` / `2.027` (el punto es separador de miles) |
| `diasem` | Día de la semana: 1 = lunes … 7 = domingo |
| `feriado` | 1 si es feriado, 0 si no |
| `diasemyfer` | Igual a `diasem`, pero vale 8 cuando `feriado` = 1 |
| `intenciones` | Total del día = barra + kiosko + inbound + instantcall |
| `barra`, `kiosko`, `inbound`, `instantcall` | Intenciones por canal. Las celdas vacías equivalen a 0 |
| `ciclo` | **Mes de impacto** (may-25 … ene-27). Distingue las filas cuando una fecha se repite |
| `dia_ciclo` | Día dentro de la ventana del mes de impacto (1 … ~54–61) |
| `CANTIDAD CICLOS IMPACTO` | Número de ciclos de ese mes de impacto que tienen su ventana de ingreso abierta ese día. Sube de 1 a ~13–14 y vuelve a 1 |

Puntos clave:
- **Cada fecha se repite una vez por cada mes de impacto que esté recibiendo intenciones ese día.** Las intenciones de esa fecha ya vienen separadas por mes de impacto según el ciclo de cada servicio.
- Rango de fechas: del 19-mar-2025 al 18-ene-2027. Meses de impacto **cerrados**: de may-25 a dic-26 (20 meses). Cada mes de impacto tiene entre 54 y 61 días de ventana.
- **Corte de datos reales: 15-dic-2026.** El impacto ene-27 tiene datos reales hasta el día 25 de su ventana de 59 días; del 16-dic-2026 al 18-ene-2027 las filas existen con valores en 0, que deben tratarse como futuros y no como ceros reales.
- dic-26 todavía no está totalmente cerrado: le faltan los días del 16 al 18-dic.
- **La base aún no incluye filas del impacto feb-27.** Hay que construirlas con el calendario 2027.
- Feriados marcados en la base: 17-abr, 18-abr, 2-may, 23-may, 11-ago, 10-oct, 3-nov, 4-nov, 25-dic, 1-ene y 2-ene (2025-2026); 16-feb, 17-feb, 3-abr, 1-may, 25-may, 10-ago, 9-oct, 2-nov y 20-nov (2026); 1-ene-2027. Hay que verificar que Navidad 2026 y Carnaval 2027 (8 y 9 de febrero, lunes y martes) estén marcados en las filas futuras.

## 4. Totales por mes de impacto (cerrados)

| Impacto | Total | Kiosko | Inbound | Barra | Instantcall | Días |
|---|---|---|---|---|---|---|
| may-25 | 8.995 | 4.689 | 2.789 | 1.192 | 325 | 61 |
| jun-25 | 9.280 | 4.306 | 3.022 | 1.650 | 302 | 58 |
| jul-25 | 10.680 | 5.141 | 3.377 | 1.797 | 365 | 61 |
| ago-25 | 9.947 | 5.239 | 2.998 | 1.382 | 328 | 59 |
| sept-25 | 9.328 | 4.794 | 2.619 | 1.619 | 297 | 57 |
| oct-25 | 10.298 | 5.477 | 3.107 | 1.406 | 308 | 61 |
| nov-25 | 7.644 | 3.748 | 2.481 | 1.199 | 216 | 56 |
| dic-25 | 8.642 | 4.583 | 2.683 | 1.181 | 195 | 61 |
| ene-26 | 7.037 | 4.039 | 2.128 | 728 | 142 | 59 |
| feb-26 | 7.167 | 3.994 | 2.187 | 843 | 143 | 57 |
| mar-26 | 8.540 | 4.990 | 2.487 | 857 | 206 | 59 |
| abr-26 | 7.943 | 4.726 | 2.396 | 801 | 20 | 54 |
| may-26 | 9.362 | 5.566 | 3.010 | 769 | 17 | 61 |
| jun-26 | 7.476 | 4.311 | 2.556 | 525 | 84 | 56 |
| jul-26 | 8.876 | 5.464 | 2.795 | 505 | 112 | 61 |
| ago-26 | 7.795 | 4.845 | 2.460 | 414 | 76 | 59 |
| sept-26 | 7.221 | 4.546 | 2.192 | 440 | 43 | 57 |
| oct-26 | 9.151 | 5.412 | 3.243 | 473 | 23 | 61 |
| nov-26 | 7.599 | 4.457 | 2.705 | 425 | 12 | 56 |
| dic-26* | 8.525 | 4.441 | 3.721 | 359 | 4 | 61 |
| ene-27** | 2.988 | 1.676 | 1.278 | 34 | 0 | 59 |

\* Le faltan los días 16 al 18-dic. \*\* Datos reales solo hasta el día 25 de la ventana (corte 15-dic-2026).

Observaciones:
- El volumen es más alto los lunes y martes y cae mucho los fines de semana y feriados.
- En inbound, dic-26 (3.721) es el valor más alto de toda la serie.
- Barra en ene-27 está en 0 hasta el 13-dic, algo que no ocurre en otros meses. Puede ser un problema de extracción; está pendiente de validar.
- Lo acumulado al día 25 de la ventana representa entre el 38 % y el 54 % del total del mes de impacto. Varía según cómo caen los fines de semana y feriados, por lo que un porcentaje promedio no sirve como factor de completitud. El impacto con el mismo calendario que ene-27 es ene-26, que al día 25 llevaba el 48,4 %. Con esa referencia, ene-27 cerraría en ~6.200 (kiosko ~3.570, inbound ~2.620). Es solo una referencia y sería el mes más bajo de la serie.

## 5. Objetivo

Proyectar las intenciones **por canal, cada canal con su propio modelo** (foco en kiosko e inbound):
1. Lo que resta del impacto **ene-27**: días 26 a 59 (del 16-dic-2026 al 18-ene-2027).
2. Todo el impacto **feb-27**, que todavía no tiene datos.

Entregable esperado: proyección diaria por canal y mes de impacto, con el total proyectado contra lo ya ingresado y, de preferencia, un rango (mínimo / esperado / máximo).

## 6. Modelo recomendado y evidencia

No se recomienda ARIMA, Prophet ni suavizamiento exponencial sobre la serie diaria, porque mezclan meses de impacto y no reconocen la ventana. Tampoco machine learning ni deep learning: con solo 20 meses cerrados se sobreajustan.

**Modelo recomendado: GLM de conteo binomial negativo (o Poisson), uno por canal:**

$$\log E[y_{m,d}] = \text{nivel}_m + \text{curva}_{\text{dia\_ciclo}} + \text{efecto}_{\text{diasem}} + \text{efecto}_{\text{feriado}}$$

- `nivel_m`: efecto fijo de cada mes de impacto (`ciclo`).
- `curva`: efecto categórico de `dia_ciclo` (la forma de la ventana).
- Tipo de día: `diasem` + `feriado` por separado (preferencia del usuario), o `diasemyfer`. En el backtest ambas dieron prácticamente el mismo error. Se prefiere `diasem` + `feriado` porque aplica el efecto feriado sobre el día en que cae (útil para el Carnaval).
- Ene-27: el nivel se estima con los 25 días reales y el modelo proyecta los días 26 a 59.
- Feb-27: sin datos, el nivel se toma del promedio de los últimos meses (en el backtest se usó el promedio de los niveles de los 3 meses previos). Es el escenario menos preciso; debe entregarse con un rango y recalcularse a medida que entren datos.

**Backtest** (proyectando cada mes con datos hasta el día 25 de su ventana; error = proyectado / real − 1):

| Mes | Real kiosko | GLM `diasemyfer` | GLM `diasem`+`feriado` | Real inbound | GLM `diasemyfer` | GLM `diasem`+`feriado` |
|---|---|---|---|---|---|---|
| sept-26 | 4.546 | +3,3 % | +2,8 % | 2.192 | −1,1 % | −1,4 % |
| oct-26 | 5.412 | −10,8 % | −10,8 % | 3.243 | −19,3 % | −19,4 % |
| nov-26 | 4.457 | +12,5 % | +13,0 % | 2.705 | +8,0 % | +8,5 % |
| dic-26 | 4.441 | +0,8 % | +0,3 % | 3.721 | −10,3 % | −10,7 % |

Métodos comparados:
- Factor de completitud (acumulado al día 25 dividido por el promedio del porcentaje histórico al día 25 de los últimos 6 meses). Errores en kiosko: +1,3 %, −11,1 %, +19,0 %, −3,2 %; en inbound: +0,8 %, −17,0 %, +19,2 %, −8,0 %. No sirve para feb-27.
- GLM usando `CANTIDAD CICLOS IMPACTO` en lugar de `dia_ciclo`: sobreestimó entre +10 % y +33 %. Un mismo número de ciclos abiertos aparece en la subida y en la bajada de la ventana, con volúmenes distintos. No usar como curva.
- GLM "sin datos del mes" (escenario feb-27). Errores en kiosko: +7,3 %, −6,1 %, +7,9 %, +7,5 %; en inbound: +16,9 %, −22,7 %, −6,0 %, −27,4 %.

Conclusión: la curva y el tipo de día funcionan bien. El error viene del **nivel de cada mes de impacto**, sobre todo en inbound (oct-26 y dic-26 subieron por encima de lo que explicaba su historia).

## 7. Qué mejoraría la exactitud

1. **Inventario activo por ciclo** (conteo de `SUBSCRIBER_ID` activos de fijo masivo por ciclo, tomado de la fotografía diaria del inventario):
   - Ponderar los ciclos abiertos cada día por su tamaño, en lugar de contar ciclos.
   - Usarlo como *offset* de exposición: $\log(\text{servicios expuestos}_{m,d})$, para modelar una tasa de intención en vez de un volumen.
   - Estimar el nivel de feb-27 con la base expuesta real.
   - Es una hipótesis no probada: hay que validarla con un backtest con y sin inventario.
2. **Calendario de eventos** como variables indicadoras: incrementos de tarifa, fin de promociones o permanencia, campañas, cambios de IVR o enrutamiento de inbound, caídas masivas, cierres u horarios de kioskos.
3. **Variables adelantadas** por mes: reclamos y averías, mora y cortes, vencimientos de contrato.
4. **Calidad de datos**: validar los ceros de barra, marcar los feriados futuros y revisar duplicados de `SUBSCRIBER_ID` dentro de un mismo impacto.
5. **Proceso**: recalcular cada día o cada semana, entregar intervalos basados en el error del backtest y hacer el backtest sobre 12 meses en varios puntos de la ventana (días 10, 25 y 40).

## 8. Pendientes para la siguiente IA

- Construir las filas del impacto **feb-27** (fecha, `diasem`, `feriado`, `dia_ciclo`, `CANTIDAD CICLOS IMPACTO`) con el **calendario 2027** que proporcionará el usuario. Si se repite el patrón de feb-26, la ventana iría del ~21-dic-2026 al ~15-feb-2027 (57 días), pero esto debe confirmarse con el calendario.
- Marcar los feriados futuros (Navidad 2026, Año Nuevo 2027, Carnaval 8 y 9 de febrero de 2027) y confirmar con el usuario si hay feriados locales o días de operación reducida.
- Tratar los ceros posteriores al 15-dic-2026 como días futuros, no como datos reales.
- Confirmar con el usuario si barra e instantcall se proyectan (por ejemplo, por participación histórica) o se excluyen.

## 9. Preferencias del usuario

- Responder en español, en párrafos, sin extenderse ni repetir información y sin emojis.
- Distinguir los hechos confirmados de los supuestos.
- No modificar código, queries ni lógica que no se haya solicitado; recomendar mejoras sin aplicarlas.
- Respaldar las respuestas con fuentes formales cuando aplique.
- Herramientas que usa: SQL (Netezza), Excel, Power Query, Tableau y Power BI.
