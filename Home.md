1. setup.py
Descripción Detallada:

Propósito: Configura el paquete python-trading-robot para su distribución e instalación.
Contenido: Utiliza setuptools para definir metadatos del paquete, como el nombre, versión, autor, descripción y más. También lee y establece el contenido del README.md como la descripción larga.


2. config/write_config.py
Descripción Detallada:

Propósito: Crea un archivo de configuración config.ini.
Contenido: Utiliza ConfigParser para añadir secciones y valores predeterminados, como CLIENT_ID, REDIRECT_URI, etc.


3. pyrobot/indicators.py
Descripción Detallada:

Propósito: Define indicadores técnicos para análisis de mercado.
Contenido: Clase Indicators que se integra con StockFrame para calcular y aplicar indicadores como RSI, MACD, medias móviles, etc.


4. pyrobot/order_status.py
Descripción Detallada:

Propósito: Gestiona el seguimiento del estado de las órdenes de trading.
Contenido: Clase OrderStatus que verifica si las órdenes están llenas, canceladas, o en otro estado.


5. pyrobot/portfolio.py
Descripción Detallada:

Propósito: Representa y gestiona un portafolio de inversiones.
Contenido: Clase Portfolio que incluye métodos para añadir activos, calcular rendimientos y otras funciones de gestión de portafolio.


6. pyrobot/robot.py
Descripción Detallada:

Propósito: Define la clase principal del robot de trading.
Contenido: Clase Robot que coordina el trading, la gestión de portafolio, y la aplicación de indicadores.


7. pyrobot/stock_frame.py
Descripción Detallada:

Propósito: Maneja marcos de datos de acciones.
Contenido: Clase StockFrame para estructurar y manipular datos del mercado.


8. pyrobot/trades.py
Descripción Detallada:

Propósito: Gestiona trades y órdenes.
Contenido: Clase Trades que define y sigue trades activos y estrategias de trading.


9. samples/trading_robot.py
Descripción Detallada:

Propósito: Script de ejemplo para demostrar el uso del robot de trading.
Contenido: Muestra la configuración inicial, ejecución de trades, y gestión de portafolio.


10. samples/trading_robot_indicators.py
Descripción Detallada:

Propósito: Ejemplo de implementación de indicadores técnicos.
Contenido: Demostración de cómo utilizar indicadores técnicos con el robot de trading.


11. samples/trading_robot_indicators_compare.py
Descripción Detallada:

Propósito: Ejemplo de comparación de diferentes indicadores técnicos.
Contenido: Script que muestra cómo analizar y comparar varios indicadores técnicos.


12. tests/test_indicators.py
Descripción Detallada:

Propósito: Tests para validar la funcionalidad de los indicadores técnicos.
Contenido: Pruebas para asegurar la precisión y el correcto funcionamiento de los indicadores.


13. tests/test_portfolio.py
Descripción Detallada:

Propósito: Tests para la clase Portfolio.
Contenido: Pruebas para verificar la correcta gestión del portafolio de inversiones.


14. tests/test_robot.py
Descripción Detallada:

Propósito: Tests para la clase principal del robot de trading.
Contenido: Pruebas para asegurar la integración y funcionamiento de las funcionalidades del robot.


15. tests/test_stock_frame.py
Descripción Detallada:

Propósito: Tests para la clase StockFrame.
Contenido: Pruebas para el manejo correcto de datos del mercado.


16. tests/test_trades.py
Descripción Detallada:

Propósito: Tests para la funcionalidad relacionada con trades y órdenes.
Contenido: Pruebas para asegurar la gestión adecuada de trades dentro del sistema.