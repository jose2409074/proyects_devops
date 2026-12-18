# Generador de contraseñas con Python

Proyecto en Python con pruebas unitarias (`pytest`), análisis de estilo (`flake8`) y flujo de integración continua en **GitHub Actions**.

## Estructura
```
password_generator/
├── generator/
│   ├── __init__.py
│   └── password_generator.py
├── tests/
│   └── test_generator.py
├── .github/
│   └── workflows/
│       └── ci.yml
├── main.py
├── requirements-dev.txt
├── .flake8
├── .gitignore
├── README.md
└── LICENSE
```

## Uso local
```bash
pip install -r requirements-dev.txt
python main.py 12
```

## Validación y pruebas
```bash
flake8 .
pytest
```
