# Desafio3AluraLatam - Telecom X — Análisis de Evasión de Clientes (Parte 2)
Desarrollar modelos predictivos capaces de prever qué clientes tienen mayor probabilidad de cancelar sus servicios.

## Objetivo
Predecir qué clientes tienen mayor probabilidad de cancelar sus servicios.

## Datos
- **7.256 clientes** con 21 variables entre demográficas, de servicio y de cuenta.
- **Desbalance de clases:** 74% activos / 26% cancelaron → resuelto con SMOTE.

## Modelos Entrenados

| Modelo | Accuracy | F1-Score |
|---|---|---|
| Árbol de Decisión | ~80% | ~0.80 |
| Random Forest | ~87% | ~0.87 |
| KNN | ~82% | ~0.82 |

**Mejor modelo: Random Forest**

## Principales Factores de Cancelación
1. Contrato mes a mes → mayor riesgo de fuga
2. Pocos meses como cliente → período más crítico
3. Gasto mensual alto → aumenta la probabilidad de cancelación
4. Servicio de fibra óptica → mayor tasa de churn
5. Sin soporte técnico → clientes más propensos a cancelar

## Estrategias de Retención
- Incentivar contratos anuales con descuentos
- Programa de bienvenida en los primeros 3 meses
- Revisar precios del servicio de fibra óptica
- Ofrecer soporte técnico gratuito a clientes en riesgo
