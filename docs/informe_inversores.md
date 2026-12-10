# Informe para inversores: ¿conviene invertir en Airbnb en Buenos Aires?

9 de diciembre de 2026 - Miguel Díaz

## Resumen ejecutivo

**Comprar un departamento en Buenos Aires para alquilarlo en Airbnb solo conviene si se lo gestiona de forma profesional y en el barrio correcto.** El departamento típico rinde menos que un alquiler tradicional; los bien gestionados rinden el doble o más.

**Números clave** (departamentos de 1 dormitorio; precios de abril de 2020, ocupación de 2019, rentabilidad bruta anual en dólares):

| Opción | Rentabilidad bruta anual | Con USD 200.000 en Palermo |
| --- | --- | --- |
| Airbnb, anuncio típico (mediana) | 0,7%–1,8% según el barrio | ≈ USD 2.900 por año |
| Airbnb, el 25% que más gana | 3%–5,5% en los barrios turísticos | ≈ USD 6.900 por año |
| Alquiler tradicional | 2,1%–3,1% según el barrio | ≈ USD 4.800 por año |
| Bono del Tesoro de EE.UU. a 10 años | 1,92% (dic. 2019) · 0,62% (abr. 2020) | ≈ USD 3.800 · 1.200 por año |

- **Por qué el típico rinde poco:** cobra unas 4 veces más por noche que un alquiler tradicional por día, pero se alquila mucho menos de 1 de cada 4 días. Para ganarle al alquiler tradicional hace falta una ocupación de **25%–35%** (90 a 130 noches al año); la mediana está en **8%–18%**. Solo el **30%** de los anuncios lo logra.
- **Dónde:** **San Telmo y San Nicolás** (departamentos más baratos, buena ocupación y demanda creciendo más rápido que la oferta). Menor riesgo: **Palermo, Retiro y Recoleta**. Con cautela: Constitución y Monserrat.
- **Qué:** un **departamento entero de 1 dormitorio** (o monoambiente).
- **Cómo:** con **gestión profesional**, propia o con una administradora, y sin cobrar por encima del mercado al empezar.
- **Riesgos principales:** la dependencia del turismo (con el COVID, la actividad cayó 95% en abril de 2020), el cepo y la brecha cambiaria, la estacionalidad y la regulación.

## Cómo se hizo el análisis

El análisis usa los datos públicos de Inside Airbnb para Buenos Aires, tomados el 26–27 de abril de 2020: **23.729 anuncios** y **387.099 reseñas** (2010–2020). Se completó con precios de compra y de alquiler tradicional por barrio publicados por la Ciudad.

- **Demanda:** como Airbnb no publica sus reservas, se usaron las **reseñas** como indicador. Cada reseña corresponde a una estadía.
- **Ocupación e ingreso:** se estimaron con el modelo de Inside Airbnb: la mitad de las estadías deja reseña, cada estadía dura 3 noches (o el mínimo del anuncio) y la ocupación tiene un tope de 70%. Se usó 2019, el último año completo antes del COVID.
- **Anuncios activos:** solo se analizó el rendimiento de los anuncios que tuvieron reseñas en 2019 (12.850, el 54%). Los demás incluyen anuncios abandonados que siguen publicados (17% del total).
- **Precios:** los anuncios estaban en dólares. Se pasaron de pesos a dólares con el tipo de cambio de la fecha de los datos ($66,38).
- **Rentabilidad:** ingreso anual ÷ precio de compra de un 2 ambientes de 42 m² en el mismo barrio, en dólares y **sin brecha cambiaria**, la situación actual y la de casi todo 2019. Es **bruta**: no descuenta costos ni impuestos.
- **Comparación:** contra el alquiler tradicional del mismo departamento y contra el bono del Tesoro de EE.UU. a 10 años de esa misma época.

Cada decisión del análisis está registrada en la bitácora del proyecto (D01–D26), y el código, en los notebooks de los Pasos 1 a 8.

## Qué encontramos

### Un mercado que crecía fuerte hasta el COVID

Las reseñas crecieron entre **68% y 87% por año** de 2015 a 2019, sin señales de agotamiento. La temporada alta va de octubre a diciembre (noviembre concentra el 11,8% del año) y julio; la baja, febrero y junio. Con el cierre de fronteras, la actividad cayó **55%** en la segunda quincena de marzo de 2020 y **95%** en abril.

### Qué tipo de propiedad: entera, y lo que pesa es la gestión

- Los **alojamientos enteros** son el 84% de los anuncios activos y ganan mucho más: ≈ USD 1.920 por año de mediana, contra ≈ USD 420 de una habitación privada.
- La **ocupación es parecida en todos los tamaños** (13%–18%); más dormitorios suben el precio por noche, no la ocupación.
- Las **valoraciones** casi no diferencian: la mediana es 97 sobre 100 y no tiene relación con el precio.
- Lo que distingue a los que más se alquilan es la **gestión profesional**: los superhosts tienen 23% de ocupación contra 8% del resto, y los anuncios que llegan a la ocupación máxima ganan unas **seis veces** más que el resto.

### Dónde: el corredor turístico

Solo 6 de los 19 barrios con suficientes datos superan el ingreso mediano de la ciudad, y todos están cerca del río y del circuito turístico: Puerto Madero, San Telmo, Palermo, Recoleta, Monserrat y San Nicolás. En Puerto Madero y Retiro la demanda crecía unos 50 puntos más rápido que la oferta; en Barracas y Constitución, al revés.

### Cuánto rinde: el típico pierde, el bien gestionado gana

En los 15 barrios con dato de alquiler tradicional, el anuncio mediano de Airbnb rinde **menos** que alquilar el mismo departamento de forma tradicional. El 25% que más gana, en cambio, lo supera en 7 de ellos, y los anuncios con ocupación máxima rinden **6,3%**, más del doble.

El resultado se sostiene aun con un supuesto de ocupación más optimista: el anuncio mediano sube de 1,33% a 2,16%, todavía por debajo del 2,54% del alquiler tradicional.

## Dónde invertir

La clasificación combina la rentabilidad del 25% de departamentos que más gana en cada barrio con la tendencia de la demanda frente a la oferta (2018→2019) y el tamaño del mercado.

&#91;embedded content: Inside Airbnb (abril de 2020) y Estadística Ciudad – GCBA (4.º trimestre de 2019) · 19 barrios con al menos 50 alojamientos enteros activos\]

| Categoría | Barrios | Regla |
| --- | --- | --- |
| Recomendado | San Telmo, San Nicolás | Rinde 4% o más y la demanda crecía más rápido que la oferta |
| Con cautela | Constitución, Monserrat | Rinde 3,5% o más, pero la oferta crecía más rápido que la demanda |
| Menor riesgo | Palermo, Retiro, Recoleta | Mercado grande (300 anuncios o más), demanda en alza y le gana al alquiler tradicional |
| Intermedio | Puerto Madero, Villa Crespo, Chacarita | Le gana al alquiler tradicional, sin destacarse |
| No recomendado | Balvanera, Villa Urquiza, Barracas, Colegiales, Belgrano, Almagro, Núñez, Caballito, Saavedra | Ni el 25% que más gana supera al alquiler tradicional del barrio |

Puerto Madero tiene el mayor ingreso por departamento, pero comprar ahí cuesta más del doble, así que su rentabilidad queda en el medio. Donde falta el dato del alquiler tradicional se usó como referencia la mediana de los demás barrios (2,54%).

## Riesgos

1. **Cepo y brecha cambiaria.** Airbnb le paga al anfitrión en pesos al tipo de cambio oficial. En abril de 2020, con cepo, cada dólar cobrado valía **0,59 dólares MEP**. Hoy prácticamente no hay brecha, pero Argentina tuvo varios períodos de cepo. Afecta igual al alquiler tradicional, no a una inversión en dólares como el bono.
2. **Dependencia del turismo.** El COVID cortó la actividad en 95% en abril de 2020. Los barrios más turísticos, como San Telmo, son los que más ganan con turismo y los más expuestos cuando se corta.
3. **Estacionalidad.** Noviembre concentra el 11,8% de la actividad del año y febrero solo el 5,7%. El ingreso no es parejo mes a mes.
4. **Más competencia.** Cuando la oferta crece más rápido que la demanda, baja la ocupación de todos. Pasaba en Barracas y Constitución.
5. **Ingreso sin contrato ni garantía.** El alquiler tradicional asegura un ingreso fijo por 2 o 3 años; en Airbnb el ingreso depende de que entren reservas. Por ese riesgo y por el trabajo de gestión, a Airbnb hay que exigirle más rentabilidad.
6. **Regulación.** En la Ciudad, la [Ley 6.255](https://boletinoficial.buenosaires.gob.ar/normativaba/norma/501695) (2019) obliga a inscribir los alquileres temporarios turísticos en un registro oficial y a contratar un seguro de responsabilidad civil; el reglamento de cada consorcio puede limitarlos. A nivel nacional, la Ley de Alquileres 27.551 llevó en 2020 los contratos tradicionales a 3 años con ajuste anual y fue derogada en diciembre de 2023: las reglas cambian seguido.
7. **Liquidez y valor del inmueble.** Un departamento tarda meses en venderse; un bono, un día. Además, su precio puede bajar: el m² en la ciudad cayó 2,2% en 2019.

## Limitaciones

1. **Ocupación estimada.** Es la limitación principal: el ingreso de Airbnb sale de un modelo basado en reseñas, no de reservas reales. Por eso se probó un supuesto más optimista; la conclusión se mantiene.
2. **Rentabilidad bruta.** No descuenta costos ni impuestos. Airbnb tiene más costos que el alquiler tradicional (expensas, servicios, muebles, comisión de la plataforma y, si se contrata, la administradora), así que en términos netos la ventaja del alquiler tradicional sobre el anuncio típico sería aún mayor.
3. **Precios de publicación.** Los precios del m² y de los alquileres son de avisos, no de operaciones cerradas.
4. **No todos los anuncios son inversiones.** Muchos son departamentos donde vive el dueño y que alquila de vez en cuando; eso baja la ocupación mediana. Un inversor profesional debería parecerse más al 25% que más gana.
5. **Unidad de referencia.** Se usó un 2 ambientes de 42 m² (el promedio de la ciudad) para todos los barrios.
6. **Datos faltantes.** No hay alquiler tradicional publicado para San Telmo, Monserrat, Constitución y Saavedra; ahí la comparación es aproximada.
7. **Un momento puntual.** Los datos son de 2019–2020. Las conclusiones describen qué hace rentable al negocio más que cifras para hoy.

## Recomendaciones para el inversor

1. **Decidir primero si va a gestionar en serio.** Airbnb solo le gana al alquiler tradicional con 90 a 130 noches alquiladas por año o más. Si no lo va a gestionar de forma profesional, directamente o con una administradora, conviene un alquiler tradicional: rinde más que el anuncio típico, con contrato, garantía y menos trabajo.
2. **Comprar un departamento entero de 1 dormitorio** (o un monoambiente). Más dormitorios suben el precio por noche, pero no la ocupación.
3. **Elegir el barrio:**
   - Primera opción: **San Telmo y San Nicolás**. En San Telmo, revisar el estado del edificio (hay muchos antiguos) y tener en cuenta que depende mucho del turismo.
   - Menor riesgo: **Palermo, Retiro y Recoleta**. Rinden algo menos, pero tienen más demanda y son más fáciles de revender.
   - Con cautela: **Constitución y Monserrat**, donde la competencia crecía más rápido que la demanda.
   - Evitar los barrios alejados del circuito turístico, donde ni los mejores anuncios le ganan al alquiler tradicional.
4. **Gestionar como un profesional:** responder rápido, conseguir buenas reseñas desde el inicio y activar la reserva instantánea, que no cuesta nada.
5. **No cobrar por encima del mercado al empezar.** Los anuncios disponibles que nunca se alquilaron pedían, en la mediana, un 44% más que la competencia de su zona.
6. **Antes de comprar,** confirmar que el reglamento del consorcio permite el alquiler temporario y prever la inscripción en el registro de la Ciudad y el seguro.
7. **Prever los riesgos:** un colchón para la temporada baja y para cortes como el del COVID, y seguir la política cambiaria, porque los ingresos se cobran en pesos.

## Fuentes

- Inside Airbnb, datos de Buenos Aires del 26–27/04/2020 (listings y reviews), provistos por Digital House para el desafío.
- [Estadística Ciudad (GCBA) – Dinámica del mercado de venta de departamentos, 4.º trimestre de 2019 (IR 1436)](https://www.estadisticaciudad.gob.ar/eyc/wp-content/uploads/2020/03/ir_2020_1436.pdf)
- [Estadística Ciudad (GCBA) – Dinámica del mercado de alquiler de departamentos, 4.º trimestre de 2019 (IR 1433)](https://www.estadisticaciudad.gob.ar/eyc/wp-content/uploads/2020/02/ir_2020_1433.pdf)
- [Zonaprop Index – Informe de mercado, diciembre de 2019](https://www.zonaprop.com.ar/noticias/wp-content/uploads/2019/10/INDEX-BA-Reporte-Mercado-2019-12.pdf)
- [Tradeweb – Government Bond Update, abril de 2020](https://tradeweb.com/newsroom/media-center/insights/blog/tradeweb-government-bond-update---april-2020) y [Convextrade – 10Y Treasury Yield 2019](https://convextrade.com/metrics/dgs10/history/2019)
- [Ley 6.255 de la Ciudad de Buenos Aires (2019)](https://boletinoficial.buenosaires.gob.ar/normativaba/norma/501695)
- [DolarHoy – cotizaciones del 2 de diciembre de 2026](https://dolarhoy.com/dolar/el-dolar-oficial-arranca-el-miercoles-en-1-640-y-el-mayorista-marco-un-nuevo-maximo-nominal-202612211390)
