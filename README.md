<img src="./assets/orbit.svg" width="100%" alt="Adrián · AI engineering and data systems · a spacecraft crossing a copper moon" />

I build AI tools that make model behavior visible. Pick a project to read the code, or expand a demo below to see where the model works and where it struggles.

<p align="center">
  <a href="https://github.com/adrianfuertes04/cita-rag"><img width="32%" src="./assets/cita.svg" alt="Cita RAG · 0.654 recall at 10 on SciFact titles" /></a>
  <a href="https://github.com/adrianfuertes04/bikecast"><img width="32%" src="./assets/bike.svg" alt="BikeCast · 48.69 trips per hour mean absolute error" /></a>
  <a href="https://github.com/adrianfuertes04/intent-router"><img width="32%" src="./assets/intent.svg" alt="Intent Router · 95.22% accuracy on automatically routed tickets" /></a>
</p>

## Explore the demos

<details open>
<summary><strong>01 &nbsp; Cita RAG</strong> &nbsp; · &nbsp; Can an English question find a Spanish passage?</summary>

[![Cita RAG ranking original Spanish passages](https://raw.githubusercontent.com/adrianfuertes04/cita-rag/bf68300/docs/preview.png)](https://github.com/adrianfuertes04/cita-rag)

Try *Where can I return a book after hours?* Compare character matches with multilingual E5 embeddings and inspect the original passage. Semantic search ranked the right answer first on **10 of 12** English questions. On a separate benchmark of 300 SciFact queries, combining rankings gave the best recall across 5,183 titles.

[Run Cita RAG](https://github.com/adrianfuertes04/cita-rag#run-the-demo) · [Retrieval experiments](https://github.com/adrianfuertes04/cita-rag#retrieval-experiments) · [Benchmark data](https://github.com/adrianfuertes04/cita-rag/blob/main/scale.json)
</details>

<details>
<summary><strong>02 &nbsp; BikeCast</strong> &nbsp; · &nbsp; How hard is it to beat a seasonal baseline?</summary>

[![BikeCast replaying hourly bike demand and forecast intervals](https://raw.githubusercontent.com/adrianfuertes04/bikecast/da951e7/docs/preview.png)](https://github.com/adrianfuertes04/bikecast)

Replay a day in Washington, DC and lower the trip limit until the evening peak exceeds capacity. Across **8,734 observed hours** in 2012, boosting reduced mean absolute error from 49.94 to 48.69 trips per hour compared with a four-week median. That small gap is why the dashboard keeps the baseline visible.

[Run BikeCast](https://github.com/adrianfuertes04/bikecast#run-the-demo) · [Annual results](https://github.com/adrianfuertes04/bikecast/blob/main/annual.json) · [Backtest code](https://github.com/adrianfuertes04/bikecast/blob/main/replay.py)
</details>

<details>
<summary><strong>03 &nbsp; Intent Router</strong> &nbsp; · &nbsp; Which support tickets need human review?</summary>

[![Intent Router showing the contributions behind a classification](https://raw.githubusercontent.com/adrianfuertes04/intent-router/1699fdd/docs/preview.png)](https://github.com/adrianfuertes04/intent-router)

Try *Can I use my card in Japan?* See which words separate the two leading intents, then raise the accuracy target. On **3,080 test tickets**, the 95% policy routed 89.74% automatically and sent 316 to review. Accuracy on the routed subset reached 95.22%.

[Run Intent Router](https://github.com/adrianfuertes04/intent-router#run-the-demo) · [Calibration](https://github.com/adrianfuertes04/intent-router/blob/main/calibration.json) · [Common mistakes](https://github.com/adrianfuertes04/intent-router/blob/main/confusions.csv)
</details>

## More projects

<table>
  <tr>
    <td width="24%" align="center"><a href="https://github.com/adrianfuertes04/riesgos-contratacion-publica"><img width="180" src="./assets/procurement.svg" alt="Public procurement in Spain" /></a></td>
    <td width="76%">
      <a href="https://github.com/adrianfuertes04/riesgos-contratacion-publica"><strong>Public procurement in Spain</strong></a>
      <p>I turn open tender records into a searchable map of buyers and suppliers. The indicators flag patterns for further review.</p>
      <code>DuckDB · Python · React</code> &nbsp; <a href="https://github.com/adrianfuertes04/riesgos-contratacion-publica/blob/main/pipelines/indicators/build_gold.py">Indicator logic ↗</a>
    </td>
  </tr>
  <tr>
    <td width="24%" align="center"><a href="https://github.com/adrianfuertes04/ClaimSense-AI"><img width="180" src="./assets/claims.svg" alt="ClaimSense AI" /></a></td>
    <td width="76%">
      <a href="https://github.com/adrianfuertes04/ClaimSense-AI"><strong>ClaimSense AI</strong></a>
      <p>A triage agent compares damage photos with policy details and retrieves similar claims. Its trace shows which tools it used.</p>
      <code>FastAPI · Qdrant · Python</code> &nbsp; <a href="https://github.com/adrianfuertes04/ClaimSense-AI/blob/main/backend/agents/triage.py">Triage agent ↗</a>
    </td>
  </tr>
  <tr>
    <td width="24%" align="center"><a href="https://github.com/adrianfuertes04/MerchantGuard-AI"><img width="180" src="./assets/merchants.svg" alt="MerchantGuard AI" /></a></td>
    <td width="76%">
      <a href="https://github.com/adrianfuertes04/MerchantGuard-AI"><strong>MerchantGuard AI</strong></a>
      <p>I use changes in transaction volume to study merchant churn, from rolling SQL comparisons to a model for the next 90 days.</p>
      <code>SQL · pandas · XGBoost</code> &nbsp; <a href="https://github.com/adrianfuertes04/MerchantGuard-AI/blob/main/src/parte2_sql.sql">SQL analysis ↗</a>
    </td>
  </tr>
</table>

## Behind the artwork

The spacecraft above is a nod to [my Lunar Lander experiment](https://github.com/adrianfuertes04/lunar_landerRL). I used a genetic algorithm to evolve the weights of a [neural network written in NumPy](https://github.com/adrianfuertes04/lunar_landerRL/blob/main/MLP.py) and teach a spacecraft to land.
