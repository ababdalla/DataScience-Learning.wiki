como creo este tipo de tabla en sql, tengo los siguientes datos y deberia ser de agregacion mensual:

cuentaid	clienteid	fechatransaccion	horatransaccion	transaccionidcore	secuenciacore	tipooperacion	estadotransaccion	tipotransaccion	causatransaccion	monedatransaccion	montotransaccion	serialoperacion	usuariooperador	terminaloperador	nodooperador	canaltransaccion	oficinacodigo	oficinadescripcion	cuentadestino	ingestion_day	ingestion_month	ingestion_year

4030096894	3164899	2024-12-25	13:42:00	329852896	1310024490	DEBITO	OPERADA	NOTA DE DEBITO AHORROS S/L	COMPRA LOCAL CON TARJETA DE DEBITO	QUETZAL	190	NULL	FISO85830	999999	FISO8583	OPERACIONES TD	16	AGENCIA CENTRAL	320	25	12	2024

Quisiera llegar a tener la tabla con este esquema donde se sumen las transacciones durante cada mes para tener un resumen:
ClienteId (Texto)
CuentaId (Texto)
AñoMes (Texto o Entero yyyymm)
MonedaCodigoTx (Texto)
CanalTransaccion (Texto)
MontoCreditos (Número decimal)
MontoDebitos (Número decimal)
TxCreditos (Número entero)
TxDebitos (Número entero)
MontoEfectivo (Número decimal)
MontoCheque (Número decimal)

Que querie puedo usar para obtenerlo?