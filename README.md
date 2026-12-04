# Teger: Spatiotemporal Covariance for Probabilistic Traffic Forecasting

**Seyed Mohamad Moghadas, Esther Rodrigo-Bonet, Bruno Cornelis, Adrian Munteanu**

*Workshop TS-LIMITS @ NeurIPS 2026 — Generalization for Time Series in Tight Settings: Latency, Inference, Memory, prIvacy and susTainability*

[Paper (OpenReview)](https://openreview.net/pdf?id=yw7MDJCbOW) ·
[OpenReview page](https://openreview.net/forum?id=yw7MDJCbOW) .
[Website](https://sites.google.com/view/teger-neurips/full-page-embed)

<img width="2720" height="1530" alt="Gemini_Generated_Image_ymql8eymql8eymql" src="https://github.com/user-attachments/assets/6376510d-5c5b-41eb-bb3f-ff3dda3296cf" />


## Abstract

Traffic forecast errors are correlated across both sensors and time, and
their scale can shift after deployment. **Teger** models this joint residual
uncertainty with a low-rank spatiotemporal covariance: a fixed sensor graph
defines a latent spatial factor, while a mixture of temporal kernels captures
dependence across forecast steps. At inference, Gaussian conditioning uses
recent residuals to refine the next predictive distribution, and an
exponential moving average (EMA) of residual magnitudes can adapt its marginal
scales. These closed-form updates leave the forecasting backbone unchanged,
so Teger can also wrap a frozen time-series foundation model.

## Method

Given a sensor graph with Laplacian \(L\), Teger learns a low-dimensional
projection \(P\) and forms the spatial precision and covariance

\[
Q = \gamma I + \beta P^\top L P,\qquad G = Q^{-1},
\]

with \(\gamma > 0\) and \(\beta \ge 0\). The graph itself is fixed; learning
\(P\) adapts how its structure is represented in the latent space.

A positive-semidefinite temporal kernel mixture \(C_t\) combines with \(G\)
and the forecaster's low-rank loadings \(U_t\) to define the joint residual
covariance:

\[
\Sigma_t^{\mathrm{bat}}
= U_t(C_t \otimes G)U_t^\top + \operatorname{diag}(d_t^{\mathrm{bat}}).
\]

At test time, conditioning on recent observed residuals updates the next
forecast's mean and covariance. The optional EMA volatility update rescales
marginal uncertainty while retaining the conditional correlation structure.
Woodbury-based evaluation exploits the low-rank representation instead of
inverting a dense covariance over all sensors and forecast steps.

## Results

The paper evaluates Teger on PeMS03, PeMS04, PeMS07, and Brussels, using LSTM,
Transformer, xLSTM, and MTGNN forecasting backbones at 15-, 30-, and
60-minute horizons. Against the temporal-only covariance baseline (TCVAR),
Teger improves aggregate probabilistic accuracy, measured by
\(\mathrm{CRPS}_{\mathrm{sum}}\), in **46 of 48** dataset–backbone–horizon
configurations, with an **11.36% average relative reduction**. It improves
over TCVAR in all 16 configurations at the 60-minute horizon.

For frozen foundation models on Brussels at 60 minutes, the reported
\(\mathrm{CRPS}_{\mathrm{sum}}\) results are:

| Forecast model | Without Teger | With Teger |
| --- | ---: | ---: |
| Chronos | 0.1798 ± 0.0010 | **0.1736 ± 0.0008** |
| Chronos 2 | 0.1679 ± 0.0012 | **0.1649 ± 0.0009** |

The foundation-model weights and point forecasts remain unchanged; Teger
adapts the residual uncertainty without fine-tuning those models.

## Limitations

Teger assumes the supplied graph is meaningful and does not learn a new
topology. An inaccurate graph may impose an unhelpful prior, and the Gaussian
low-rank model cannot represent heavy-tailed or multimodal residuals.

## Citation

```bibtex
@inproceedings{
moghadas2026teger,
title={Teger: Spatiotemporal Covariance for Probabilistic Traffic Forecasting},
author={Seyed Mohamad Moghadas and Esther Rodrigo-Bonet and Bruno Cornelis and Adrian Munteanu},
booktitle={Workshop TS-LIMITS @NeurIPS 2026 -- Generalization for Time Series in Tight Settings: Latency, Inference, Memory, prIvacy and susTainability},
year={2026},
url={https://openreview.net/forum?id=yw7MDJCbOW}
}
```
