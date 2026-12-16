# TC - Sistema Inteligente de Soporte a la Toma de Decisiones (Automóviles)

## Descripción
Sistema que integra ML (Random Forest, SVR), Lógica Difusa (scikit-fuzzy) y Algoritmo Genético (DEAP) para predecir el precio de autos importados y evaluar su riesgo económico.

## Dependencias
Ver `requirements.txt`. Instalar con:
pip install -r requirements.txt

## Orden de ejecución
1. `01_modulo_ml.ipynb` → genera `best_ml_model.pkl`, `ml_preds_test.npy`, `X_test.csv`
2. `02_modulo_conocimiento.ipynb` → genera `final_risks.npy`, `resultados_modulo2.csv`
3. `03_modulo_optimizacion.ipynb` → genera `selected_features.npy`
4. `04_integracion.ipynb` → muestra la cadena de decisión completa

## Dataset
UCI Automobile Data Set (`imports-85.data`), separado por comas, valores faltantes como `?`.