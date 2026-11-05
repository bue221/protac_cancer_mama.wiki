# Wiki Oficial: Simulación Computacional del Complejo Ternario PROTAC `HSP90α – [AUY922–PEG2–VH032] – VHL`

Bienvenido a la **Wiki científica y técnica** del proyecto **`protac_cancer_mama`**. Esta documentación detalla el diseño racional, la parametrización electrostática con **Meeko**, el docking secuencial en **AutoDock Vina v1.2.5**, la optimización de la **Interfaz Proteína–Proteína (PPI)** y la validación termodinámica de nuestra quimera dirigida a la proteólisis (**PROTAC**) contra **HSP90-α** en cáncer de mama.

---

## Mapa de Navegación de la Wiki

### I. Documentación Científica y Técnica Paso a Paso
1. 📘 **[01 — Fundamentos Biológicos y Químicos](https://github.com/bue221/protac_cancer_mama/wiki/01-Fundamentos-Biologicos-y-Quimicos)**
   * El rol de la chaperona **HSP90-α** en cáncer de mama, el reclutamiento de la ubiquitina ligasa E3 **VHL**, el sistema ubiquitina–proteasoma y la anatomía química de `NVP-AUY922 + PEG2 + VH032`.
2. ⚙️ **[02 — Arquitectura y Pipeline Computacional](https://github.com/bue221/protac_cancer_mama/wiki/02-Arquitectura-y-Pipeline-Computacional)**
   * Cómo se construyó el modelo 3D desde código SMILES (`RDKit ETKDGv3` + `MMFF94s`), por qué se separan los archivos `.pdb`, cómo asigna `Meeko` las cargas de Gasteiger y el árbol de torsión `.pdbqt`, cómo funcionan las *Grid Boxes* en `AutoDock Vina` y cómo se optimizó el abrazo PPI.
3. 📊 **[03 — Análisis Fisicoquímico, Termodinámico y Estabilidad](https://github.com/bue221/protac_cancer_mama/wiki/03-Analisis-Fisicoquimico-y-Estabilidad)**
   * Cómo interpretar $\Delta G$, la constante de disociación $K_d$, la energía intermolecular ternaria, la ausencia de choques estéricos ($< 2.5\text{ \AA}$) y los contactos cooperativos PPI.
4. 🖥️ **[04 — Guía de Visualización 3D y Ejecución Local](https://github.com/bue221/protac_cancer_mama/wiki/04-Guia-Visualizacion-3D-y-Ejecucion)**
   * Cómo usar el visor web 3D interactivo (`3Dmol.js`) y comandos listos para **PyMOL** y **UCSF ChimeraX**.

### II. Referencia Rápida y Escalamiento Experimental
5. 📖 **[Glosario Bioinformático y Químico](https://github.com/bue221/protac_cancer_mama/wiki/Glosario-Bioinformatico)**
   * Definiciones claras de *PROTAC*, *Warhead*, *Degrón*, *SMILES*, *SDF vs. PDB vs. PDBQT*, *Gasteiger*, *Grid Box* e *Interfaz PPI*.
6. ❓ **[Preguntas Frecuentes (FAQ)](https://github.com/bue221/protac_cancer_mama/wiki/Preguntas-Frecuentes-FAQ)**
   * Respuestas a las dudas clave sobre separación de estructuras, uso de AutoDock Vina, cierre de la brecha entre proteínas y limpieza de dominios.
7. 🚀 **[Hoja de Ruta: HADDOCK, AlphaFold 3 y Dinámica Molecular (MD)](https://github.com/bue221/protac_cancer_mama/wiki/Hoja-de-Ruta-HADDOCK-y-Dinamica-Molecular)**
   * Protocolo para escalar este complejo a servidores **AlphaFold 3**, **HADDOCK 2.4** y simulaciones de **Dinámica Molecular en agua explícita (`GROMACS` / `OpenMM`)**.

---

## Resumen Ejecutivo de Métricas del Complejo Ternario

| Parámetro Evaluado | Resultado | Estado |
| :--- | :---: | :---: |
| **Afinidad Bolsillo HSP90 (`NVP-AUY922`)** | **`-9.489 kcal/mol`** ($K_d \approx 110.8\text{ nM}$) | ✅ Alta afinidad nanomolar |
| **Afinidad Bolsillo VHL (`VH032`)** | **`-6.561 kcal/mol`** ($K_d \approx 15.5\ \mu\text{M}$) | ✅ Unión estable en degrón E3 |
| **Energía Intermolecular Ternaria (Vina)** | **`-15.885 kcal/mol`** | ✅ Sinergia en ambos bolsillos |
| **Choques Estéricos Severos ($< 2.5\text{ \AA}$)** | **`0 choques`** ($d_{\min} = 2.729\text{ \AA}$) | ✅ Sin colisión atómica |
| **Contactos Cooperativos PPI** | **`121 pares < 5.0 Å`** (`308 pares < 6.0 Å`) | ✅ Interfaz PPI amplia |
| **Extensión del Puente `PEG2`** | **`7.00 Å`** (conformación *gauche*) | ✅ Sin tensión mecánica |
