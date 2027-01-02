# Descripción del proyecto — Bybit Trading Bot

## Resumen

**Bybit Trading Bot — Paper & Live Mode** es un proyecto de referencia en Python. La versión actual simula operaciones con precios sintéticos sin conexión a Bybit; la integración con datos en tiempo real y ejecución de órdenes queda pendiente.

El objetivo principal no es prometer beneficios, sino demostrar una arquitectura segura con separación entre estrategia, control de riesgo, ejecución y registro de operaciones.

## Funciones principales

- simulación paper sin conexión;
- configuración para varios símbolos;
- gestión de riesgo en memoria;
- registro de operaciones en CSV y salida de terminal;
- comprobación de configuración del modo live, sin envío de órdenes.

El consumo de WebSocket y las alertas externas son integraciones previstas. El [punto de entrada live](../src/multi_live_bot_ws.py) solo comprueba la configuración, las confirmaciones locales y la presencia de variables de credenciales; no autentica contra Bybit ni verifica permisos o conectividad con testnet. La simulación offline no necesita superar esa comprobación. El punto de entrada paper pasa explícitamente el modo `paper` al gestor de riesgo; cambiar la variable de entorno `TRADING_MODE` no convierte ese programa en un ejecutor real. La configuración lee `LOG_LEVEL`, pero ambos puntos de entrada usan llamadas directas a `print` y aún no aplican ese nivel al registro de terminal.

## Flujo

```text
Precios sintéticos
      ↓
Estrategia de demostración
      ↓
Gestor de riesgo
      ↓
Simulación de entrada y salida
      ↓
Registro CSV
```

## Seguridad

- paper trading por defecto;
- no se necesitan claves API para la simulación sin conexión;
- límites de posición;
- control de pérdidas;
- activación por símbolo según la configuración local (sin validación de símbolos en el mercado real);
- las verificaciones de seguridad de una futura ejecución real aún están pendientes.

Consulta el [ejemplo de salida](../examples/sample_output.md). Para los símbolos ausentes del diccionario de precios, el programa utiliza un precio sintético de `1.0`, no una cotización real. La simulación utiliza una variación favorable fija del 0,1 % y no incluye comisiones, financiación ni deslizamiento; su resultado no demuestra rentabilidad. La [estrategia de demostración](../src/strategy.py) determina el sentido de la operación según la paridad de la parte entera del precio y devuelve una confianza fija de 0,75; ese valor no es una probabilidad medida. El gestor de riesgo guarda el estado en memoria y no implementa el reinicio por día ni la restauración desde el CSV. Consulta las [notas de arquitectura](architecture.md) para distinguir los controles de ejemplo de las protecciones aún pendientes.

## Aviso

Este repositorio tiene fines educativos y de portafolio. No constituye asesoramiento financiero y no garantiza beneficios.
