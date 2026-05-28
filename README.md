# Trading Bot — NYSE Strategy

Bot automatizado para buscar, analizar y operar acciones en la **Bolsa de Valores de Nueva York (NYSE)**.

## Descripción

Este proyecto implementa un bot de trading algorítmico que:

- 🔍 **Busca** oportunidades de inversión en el mercado NYSE
- 📊 **Analiza** indicadores técnicos y fundamentales de acciones
- ⚡ **Opera** automáticamente siguiendo una estrategia definida
- 📈 **Monitorea** posiciones abiertas y gestiona el riesgo

## Estructura del proyecto

```
trading/
├── src/
│   ├── scanner/        # Búsqueda y filtrado de acciones
│   ├── analyzer/       # Análisis técnico y fundamental
│   ├── strategy/       # Lógica de la estrategia de trading
│   ├── broker/         # Integración con broker (órdenes)
│   └── utils/          # Utilidades compartidas
├── tests/              # Pruebas unitarias e integración
├── config/             # Configuración de la estrategia
├── data/               # Datos históricos y logs
├── requirements.txt
└── README.md
```

## Requisitos

- Python 3.10+
- Cuenta en un broker compatible (ej. Alpaca, Interactive Brokers)
- API key del proveedor de datos de mercado (ej. Polygon.io, Yahoo Finance)

## Instalación

```bash
git clone https://github.com/dcamposr/trading.git
cd trading
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Configuración

Copia el archivo de ejemplo y configura tus credenciales:

```bash
cp config/settings.example.yml config/settings.yml
```

Edita `config/settings.yml` con tus API keys y parámetros de la estrategia.

## Uso

```bash
python src/main.py --mode paper    # Modo simulación (sin dinero real)
python src/main.py --mode live     # Modo en vivo
```

## ⚠️ Aviso de riesgo

> Este software es solo para fines educativos y de investigación.
> Operar en mercados financieros conlleva riesgos significativos de pérdida de capital.
> Úsalo bajo tu propia responsabilidad.

## Licencia

MIT
