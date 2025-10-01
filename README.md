# Proyecto Seminario API

# 🏛 Proyecto Seminario API - Predicción de CPI

[![Python](https://img.shields.io/badge/python-3.13-blue.svg)](https://www.python.org/) 
[![FastAPI](https://img.shields.io/badge/FastAPI-0.101.0-lightblue.svg)](https://fastapi.tiangolo.com/) 
[![Poetry](https://img.shields.io/badge/Poetry-1.7.0-blueviolet.svg)](https://python-poetry.org/)
[![Tests](https://img.shields.io/badge/tests-passing-brightgreen.svg)]()

---

## 1️⃣ Problema

El objetivo de este proyecto es construir una **API** capaz de predecir el **Indice de corrupción Percibida (CPI)** de 180 paises usando un **modelo de Machine Learning**.  
La API recibe información histórica de CPI y sus indicadores relacionados; como numero de fuentes de consulta, error estandar y toma como referencia más de 10 años como historico. Validando los datos de entrada y devolviendo predicciones del CPI para el 2025.

---

## 2️⃣ Datos

Se utilizan datos históricos de Colombia:

- **CPI Score rezagos:** Datos de 2023 y 2024.  
- **Fuentes y error estándar:** Información sobre confiabilidad y errores de medición.  

Todos los datos son validados mediante **Pydantic v2**, con rangos estrictos:

| Campo                  | Tipo   | Rango/Valores                                  |
|------------------------|-------|-----------------------------------------------|
| `Sources`              | int   | 3 a 10                                        |
| `Standard_error`       | float | 0.60 a 8.30                                   |
| `CPI_Score_lag1`       | float | 1.0 a 100.0                                   |
| `CPI_Score_lag2`       | float | 1.0 a 100.0                                   |
| `flag_imputed_Sources` | int   | 0 o 1                                         |
| `flag_imputed_SE`      | int   | 0 o 1                                         |

---

## 3️⃣ Cómo correr el proyecto

### 🔹 Requisitos

- Python >= 3.11  
- Poetry (recomendado)  

### 🔹 Instalación

1. Clona el repositorio:

```bash
git clone <https://github.com/JoseDarioHernandez2/Proyecto_seminario_API>
cd Proyecto_seminario_API
# -------------------------------------------
# -------------------------------------------

# instalar dependencias 

poetry install

# Levanta la API en modo desarrollo:

poetry run uvicorn SRC.API.main:app --reload --host 127.0.0.1 --port 8000

# Corre los tests para validar la API:

poetry run python -m pytest -v TESTS/

# Endpoints

#🔹 Health Check

 Ruta: /health
 Método: GET
 Descripción: Verifica que la API está corriendo.
  Ejemplo con curl:

curl -X GET http://127.0.0.1:8000/health

# Respuesta esperada:

{
  "status": "ok"
}

# Predicción CPI
 Ruta: /predict
 Método: POST
 Descripción: Devuelve la predicción del CPI según los datos de entrada.
 Payload válido (InputData):

{
  "Sources": 5,
  "Standard_error": 1.5,
  "CPI_Score_lag1": 50.0,
  "CPI_Score_lag2": 45.0,
  "flag_imputed_Sources": 0,
  "flag_imputed_SE": 1
}

# Errores comunes:

# 422 Unprocessable Entity: si algún campo está fuera de los rangos o con tipo incorrecto.

# Tests

# Todos los tests están en TESTS/test_api_contract.py y cubren:

Health check

Payload válido

Payload inválido

Ejecutar tests:

poetry run python -m pytest -v TESTS/

# 6️⃣ Notas adicionales
- La API está construida con FastAPI y validada con Pydantic v2.
- Para producción, se recomienda desplegar con Uvicorn + Gunicorn y un entorno seguro.
- Los tipos y rangos de InputData son estrictos para garantizar la calidad de las predicciones.

# 7️⃣ Desarrollado por:

- Jose Dario Hernandez Caro
- Alisson Fernanda Gamba Casas
