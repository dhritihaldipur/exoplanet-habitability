# Finding Earth's Twins: Ranking Exoplanets by Earth-Likeness

An exploratory data analysis of the NASA Exoplanet Archive ranking rocky exoplanets by physical similarity to Earth across radius, equilibrium temperature, and stellar insolation.

## Methodology

1. **Filtering:** Cleaned raw NASA Exoplanet Archive records and filtered for likely rocky planets with radii between `0.5` and `1.6` Earth radii ($R_\oplus$).
2. **Feature Gap:** Computed each planet's normalized deviation from Earth across three parameters: planetary radius, equilibrium temperature, and incident stellar flux (insolation).
3. **Similarity Scoring:** Mapped each parameter gap onto a `[0, 1]` scale using `score = 1 / (1 + gap)` and averaged the three component scores into a composite **Earth-Likeness Score**.

## Results

Top 5 highest-scoring candidates in the filtered dataset:
1. **Teegarden's Star b**
2. **TOI-700 d**
3. **Kepler-1649 c**
4. **Wolf 1069 b**
5. **TOI-700 e**

## Limitations
* Measures physical parameter similarity rather than true habitability—atmospheric composition, surface water, magnetic fields, and host-star flare activity are not modeled.
* Assigns equal weight (`1/3` each) to radius, temperature, and insolation.

## Tools & Usage
* **Stack:** Python, Pandas, NumPy, Matplotlib, Seaborn (Google Colab)
* Open the notebook in Google Colab or Jupyter (`exoplanet_habitability.ipynb` — *update filename to match your repo*) and run all cells to reproduce the filtering, scoring, and plots.
