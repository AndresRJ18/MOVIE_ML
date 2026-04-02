# Sílabo vs Proyecto — Mapa de Conexiones

> Hoy: **Semana 3 (1-2 abril)** — Gradiente Descendente

---

## Conexión directa: cada tema del curso aparece en el proyecto

| Semana | Tema del Curso | Dónde aparece en el proyecto | Notebook |
|---|---|---|---|
| 1-2 | Cálculo y Funciones Convexas | La función de pérdida de MF es convexa en P y Q por separado | `04` |
| **3** | **Gradiente Descendente** | **SGD en Matrix Factorization — el corazón del proyecto** | **`04`** |
| 4 | Métodos Subgradientes | La regularización L2 (norma) se deriva como subgradiente | `04` |
| 5 | Dualidad y Multiplicadores de Lagrange | El término λ(‖P‖²+‖Q‖²) es un problema de Lagrange relajado | `04` |
| 6 | KKT | Las condiciones de optimalidad del MF regularizado | `04` |
| 9 | Álgebra Lineal | Producto de matrices P·Qᵀ, normas, operaciones vectoriales | Todos |
| 10 | Autovalores y Autovectores | Base matemática de la factorización de matrices | `04` |
| **11-12** | **SVD I y II** | **MF es SVD aproximado — conexión directa y profunda** | **`04`** |
| 13 | PCA | PCA usa SVD; se puede aplicar para reducir dimensión del tag soup | `03` |
| 14 | Aplicaciones de ML | El proyecto entero es una aplicación de ML | Todos |

---

## Por qué SGD (Semana 3) es el núcleo del proyecto

Están en la semana exacta. Lo que el profesor explica esta semana es **literalmente** lo que implementa el Estudiante B:

**Lo que enseña el curso:**
```
θ ← θ - α · ∇L(θ)
```

**Lo que hace el proyecto** (caso concreto con dos parámetros P y Q):
```
error = r_ui - p_u · q_i          ← calcular error
p_u ← p_u + α(error·q_i - λ·p_u) ← actualizar con gradiente negativo
q_i ← q_i + α(error·p_u - λ·q_i) ← actualizar con gradiente negativo
```

La única diferencia: en lugar de un vector θ, hay dos matrices P y Q. Las ecuaciones son la derivación directa del gradiente de la función de pérdida.

---

## Conexión con SVD (Semanas 11-12) — La más importante

Cuando lleguen a SVD el proyecto se vuelve mucho más rico:

**SVD dice:** cualquier matriz R se puede descomponer exactamente como R = U·Σ·Vᵀ

**Matrix Factorization dice:** aproximar R ≈ P·Qᵀ con k dimensiones pequeñas

La conexión es directa:
- P corresponde a U·√Σ (usuarios en espacio reducido)
- Q corresponde a V·√Σ (películas en espacio reducido)
- k en MF = número de valores singulares que conservamos en SVD

**Para el informe:** en semanas 11-12 pueden agregar una sección explicando que MF es una SVD aproximada aprendida por gradiente en lugar de calculada exactamente. Eso eleva mucho la calidad del informe.

---

## Fechas Críticas y Qué Tener Listo

### Evaluación Proyecto I — 30 de abril (Semana 7)

**Deben tener funcionando:**
- [ ] `01_data_exploration.ipynb` — EDA completo con gráficos
- [ ] `02_preprocessing.ipynb` — datos limpios, tag soup, ratings simulados
- [ ] `03_content_based.ipynb` — recomendaciones funcionando (get_recommendations)
- [ ] `04_matrix_factorization.ipynb` — SGD corriendo, **curva de convergencia graficada**

**Lo más importante para esta evaluación:** la curva de convergencia del SGD. Es la evidencia visual de que dominan el tema de la semana 3 (gradiente descendente).

**Pueden mostrar:** ecuaciones del gradiente derivadas a mano + gráfico de Train/Test RMSE por época.

---

### Práctica Calificada I — 9 de abril (Semana 4)

Temas: Gradiente Descendente + Métodos Subgradientes. Estudiar:
- Derivación de ∂L/∂P y ∂L/∂Q en la función de pérdida del MF
- Por qué la regularización L2 evita overfitting (conexión con normas)
- El loop SGD: por qué baraja los datos en cada época

---

### Examen Parcial — 7 de mayo (Semana 8)

Cubre Unidad I: Cálculo, Convexidad, Gradiente, Subgradientes, Lagrange, KKT.
Todo esto está en el notebook 04. Revisar la derivación matemática del MF.

---

### Práctica Calificada II — 4 de junio (Semana 12)

Temas: SVD I y II. Conectar con el proyecto:
- SVD exacta vs MF aproximada por SGD
- Los k factores latentes como valores singulares truncados
- Por qué k=20 (o el k óptimo encontrado) captura la mayor varianza

---

### Evaluación Proyecto II — 25 de junio (Semana 15)

**Deben tener todo terminado:**
- [ ] Los 6 notebooks corriendo sin errores
- [ ] Informe completo (todas las secciones)
- [ ] Slides de 20 minutos
- [ ] Tabla comparativa de los 3 modelos con métricas

**Para esta evaluación agregar (con lo aprendido en semanas 11-14):**
- Explicación de MF como SVD truncada (semanas 11-12)
- Opcionalmente: PCA sobre la matriz TF-IDF para reducir dimensión (semana 13)

---

## Roadmap Semana a Semana

```
Sem 3  (ahora)    → Estudiar SGD con el notebook 04. El código ya está escrito,
                    entender cada línea del loop de entrenamiento.

Sem 4  (7 abr)    → Estudiante B termina notebook 04 funcional.
                    Práctica Calificada I: derivar gradientes de MF a mano.

Sem 5  (15 abr)   → Estudiante A termina notebooks 01, 02, 03.
                    Estudiante C empieza notebook 05 (KNN).

Sem 6  (22 abr)   → Estudiante C termina notebook 05.
                    Empezar borrador del informe (secciones Intro + Metodología).

Sem 7  (30 abr)   → EVALUACIÓN PROYECTO I
                    Tener: notebooks 01-04 + curva de convergencia + demo.

Sem 8  (7 may)    → EXAMEN PARCIAL. No tocar el proyecto esta semana.

Sem 9-10 (may)    → Estudiante C termina notebook 06 (evaluación comparativa).
                    Estudiante B escribe Estado del Arte en el informe.

Sem 11-12 (may)   → Aprender SVD → enriquecer la sección de MF en el informe.
                    Práctica Calificada II: SVD y su relación con MF.

Sem 13 (10 jun)   → PCA → opcional: agregar análisis PCA al notebook 03.
                    Informe: 80% completo.

Sem 14 (17 jun)   → Ensayo de presentación. Refinar slides.
                    Informe: 100% completo.

Sem 15 (25 jun)   → EVALUACIÓN PROYECTO II — presentación final.

Sem 16 (2 jul)    → EXAMEN FINAL.
```

---

## Lo que Pueden Decir en la Presentación Cuando Pregunten

**"¿Por qué usaron SGD y no la solución exacta (SVD)?"**
> SVD calcula la factorización exacta pero requiere O(mn·min(m,n)) operaciones — costoso para matrices grandes. SGD escala linealmente con el número de ratings conocidos y permite aprendizaje incremental. En producción (Netflix, Spotify) usan variantes de SGD por exactamente esta razón.

**"¿Por qué la función de pérdida tiene el término λ?"**
> Es regularización L2 (Ridge). Sin él, P y Q crecen sin límite para ajustarse exactamente al train, perdiendo capacidad de generalizar al test. El λ penaliza vectores latentes de norma grande — es la condición de KKT de la semana 6.

**"¿Cómo saben que el SGD convergió?"**
> El gráfico de convergencia (notebook 04): Train RMSE y Test RMSE disminuyen por época y se estabilizan. Si el Test RMSE empieza a subir mientras el Train sigue bajando, hay overfitting → necesitamos más λ o menos épocas.

**"¿Cuál es el mejor modelo?"**
> Depende del criterio: MF+SGD tiene el mejor RMSE (predicción de ratings). Content-Based tiene mayor cobertura y no necesita historial de usuarios. KNN es el más interpretable. En la práctica se usan sistemas híbridos.
