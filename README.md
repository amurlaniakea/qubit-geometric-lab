# Qubit-Geometric-Lab

**Demo interactiva en vivo:** [amurlaniakea.github.io/qubit-geometric-lab](https://amurlaniakea.github.io/qubit-geometric-lab/)

![Vista previa de Qubit-Geometric-Lab](assets/preview.png)

Laboratorio web interactivo (0 dependencias externas) para explorar estados de un qubit en la Esfera de Bloch y estados de dos qubits mediante matrices de densidad, traza parcial, entropía de Von Neumann y el parámetro CHSH de Bell.

## Qué muestra la simulación

* **Esfera de Bloch y compuertas ($H$, $S$, $X$, $Z$, $T$, $\mathrm{CNOT}$):** Visualización en Canvas 2D con rotación interactiva y contracción del vector de Bloch cuando el estado reducido pierde pureza por entrelazamiento.
* **Motor de matrices de densidad ($2\times 2$ y $4\times 4$):** Cálculo explícito de amplitudes complejas, pureza $\mathrm{Tr}(\rho^2)$, entropía de Von Neumann en bits y correlaciones no locales de Bell (CHSH frente al límite clásico $2.0$ y al límite de Tsirelson $2\sqrt{2}$).

## Honestidad pedagógica

Simulación numérica didáctica en JS puro para estados puros y mixtos de hasta dos qubits con decoherencia/entrelazamiento parametrizado; no simula hardware cuántico real, corrección de errores ni sistemas de muchos cuerpos.

## Licencia

Este proyecto se distribuye bajo la licencia **GNU Affero General Public License v3.0 o posterior (AGPL-3.0-or-later)**. Consulta el archivo [LICENSE](LICENSE) para más detalles.

## 📧 Contacto

- **Autor**: Pedro Sordo Martínez
- **e-mail**: amurlaniakea@gmail.com
- **Hugging Face**: [MagoPredator](https://huggingface.co/MagoPredator)
