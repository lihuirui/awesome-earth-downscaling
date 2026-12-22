# STATUS — awesome-earth-downscaling

**Updated:** 2026-12-22 (Asia/Shanghai)

## First-fill method
- Gemini/agy capacity was saturated; first content authored via lightweight WebSearch + WebFetch + `gh` repo search (quota-conscious).
- All arXiv abs / GitHub / NVIDIA docs links in README were checked reachable (HTTP 200) where noted in the fill session.
- Prefer verified links; omit rather than invent.

## Coverage
- Strong: NVIDIA Earth-2 / CorrDiff, diffusion downscaling, DeepSD, surveys, common toolkits/datasets.
- Partial: hydrology-specific methods (starter set); classical SDSM literature pointers are high-level.
- Gaps / TODO:
  - Expand 2025–2026 arXiv sweep when export.arxiv.org rate limits ease
  - Add more hydro runoff / flood-oriented DL downscaling papers with verified code
  - Link official SDSM / ClimDown paper DOIs in classical section
  - Optional: bibtex export from papers.json
  - Track arXiv ID for SIMOGroup/CorrFlow when published (repo pushed 2026-11-09; title still has no matching arXiv)
  - Optional backlog (predate this sweep; not added): CORDEX-ML-Bench [[arXiv:2606.29172](https://arxiv.org/abs/2606.29172)]; China 3 km CorrDiff [[arXiv:2512.05377](https://arxiv.org/abs/2512.05377)]; analog-initialized latent transport km-scale downscaling [[arXiv:2610.03736](https://arxiv.org/abs/2610.03736)]; CEDDAR precip diffusion [[DOI](https://doi.org/10.5194/egusphere-2026-1139)] [[code](https://github.com/TheaQG/CEDDAR)] (EGUsphere discussion started 2026-03-09; no arXiv); scale-adaptive joint spatiotemporal SR [[arXiv:2604.21903](https://arxiv.org/abs/2604.21903)] [[code](https://github.com/mdefez/Precipitation_Dowscaling)] (v1 April 2026; v2 2026-11-19)

## Update routine
Every ~3 days: search new arXiv/GitHub hits for weather/climate/hydro downscaling + Earth-2/CorrDiff; merge verified entries into README + data/papers.json; push if changed.

## 2026-12-22 — Incremental sweep (post 2026-12-19)
Added **2** verified papers (arXiv abs + HTML HTTP 200):
- ALP-FINEv1.0: Investigating kilometre-scale super-resolution for bias-corrected climate projections over Switzerland [[arXiv:2612.31163](https://arxiv.org/abs/2612.31163)] — separates bias correction of ~12 km RCM projections from ML super-resolution (deterministic U-Net, residual diffusion, conditional flow matching) to 1 km MeteoSwiss analysis; daily temperature and precipitation; paired vs unpaired evaluation. v1 submitted 2026-12-18 17:09 UTC, listed 2026-12-21. Placed under Diffusion & Generative and Hydrology. Paper links GitHub AsthanaShivanshi/ALP-FINEv1.0 (HTTP 404 at check time) and Zenodo 10.5281/zenodo.24281964 (403 to automated access); no code link added.
- DownViT: A CRPS-Based Alternative to Generative Models for Climate Precipitation Downscaling [[arXiv:2612.29482](https://arxiv.org/abs/2612.29482)] + [code: SantanderMetGroup/deep4downscaling](https://github.com/SantanderMetGroup/deep4downscaling) (HTTP 200; package contains stochastic CRPS-trained NoisyViT by the same authors) — noisy ViT ensemble downscaling on CORDEX-ML-Bench Alps (~2° → ~0.11° precipitation). v1 dated 2026-10-30 but appeared in the arXiv listing of 2026-12-21. Placed under Transformer & Neural Operators and Hydrology.

Skipped: thunderstorm ML guidance comparing convection-permitting vs parameterizing ensembles (2612.31047; postprocessing, not downscaling); generic image/video SR (FAHA-SR 2612.31011); FOCO PDE test-time refinement (2612.30221). GitHub-only repos without a verified paper: JiqiangXIE/VCD-flood-downscaling (volume-conserving flood downscaling code "accompanying the paper", no arXiv/DOI found), yinruei/s2s-ai-downscaling-eval-2026 (CorrDiff 2 km S2S evaluation over Taiwan), a4glabs/sonny-zoom (still no paper), FENRIR315/Weather_Downscaling, Anjaliasanv123/delhi-no2-downscaling (student experiment). Earth2Studio still 1.0.0. CorrFlow still no matching arXiv entry. arXiv listings checked through Mon 2026-12-21 (Tue 2026-12-22 announcement not yet relevant at run time). Sep–Oct 2026 backfill candidates remain pending. Method: arXiv listing/search pages + export API + abs/HTML pages + GitHub search via gh + HTTP checks (agy not used this run).

## 2026-12-19 — Incremental sweep (post 2026-12-16)
Added **2** verified papers (arXiv abs + HTML HTTP 200; no public code found):
- What Does Topography Tell a Flood Map Downscaling Model? [[arXiv:2612.27768](https://arxiv.org/abs/2612.27768)] — empirical study of topographic guidance for flood map downscaling on the Gisborne (NZ) TG-PFT benchmark; v1 submitted 2026-12-17 02:20 UTC; placed under Hydrology. Companion to TG-PFT (2612.06336). Code "will be made publicly available".
- HFPLD: Latent Diffusion with a Detail Prior for Continuous Remote Sensing Super-Resolution [[arXiv:2612.27968](https://arxiv.org/abs/2612.27968)] — continuous optical RS image SR (AID / DOTA / DIOR); v1 submitted 2026-12-17 05:50 UTC; placed under Remote Sensing Spatial Downscaling / Deep Learning.

Skipped: DeepRisk (2612.26174; end-to-end climate-model → downscaling → infrastructure-risk chain, focus on risk evaluation rather than a downscaling method); GitHub-only repos without a verified paper: a4glabs/sonny-zoom (created 2026-12-16; generative downscaling of coarse AI weather forecasts to 2 km over Taiwan on the CorrDiff CWA benchmark — revisit if a paper appears), Vinayakagargi/Leakage-Aware-Parcel-Level-Downscaling-of-SMAP-Soil-Moisture (datasets for an unpublished manuscript). Earth2Studio still 1.0.0. CorrFlow still no matching arXiv entry. arXiv listings checked through Fri 2026-12-18. Sep–Oct 2026 backfill candidates remain pending. Method: arXiv export API + listing/search pages + abs/HTML pages + GitHub search via gh + HTTP checks (agy not used this run).

## 2026-12-16 — Incremental sweep (post 2026-12-13)
Added **2** verified papers (arXiv abs + HTML HTTP 200):
- AnaMorph [[arXiv:2612.23252](https://arxiv.org/abs/2612.23252)] — analog-initialized latent transport for probabilistic downscaling of IFS (~31 km) to km-scale regional products across five European domains (incl. precipitation); v1 submitted 2026-12-14 19:45 UTC; placed under Diffusion & Generative. Follow-up to backlog item 2610.03736 (single author, Sept 2026). The experiment-scripts repo linked in the paper (OpheliaMiralles/downscaling_flowmatch_transport) returned HTTP 404, so no code link recorded.
- TerraZoom-RAE [[arXiv:2612.23633](https://arxiv.org/abs/2612.23633)] + [project page](https://terrazoom-rae.github.io/) — arbitrary-scale (up to 29.5×) generative SR of Sentinel-2 RGB via flow matching in DINOv2 representation space; v1 submitted 2026-12-15 03:10 UTC; placed under Remote Sensing Spatial Downscaling / Deep Learning. Code "coming soon".

Skipped: DA-GDAD HRSI-guided DSM super-resolution (2612.21763; urban 3D DSM, computer vision); TerraWorld EO generative foundation model (2612.20684; SR is one of six tasks, not downscaling-focused); spatial disaggregation of temporally dependent data (2612.22009; stat.ME theory, no earth-science application); DiGAConv pansharpening (2612.14232; submitted 12-09, pansharpening); AlphaCast diffusion weather forecasting (2612.23267; forecasting, not downscaling); "Climate in a Bottle" v3 (2505.06474; revision of 2025 paper); RoughNet sea-ice roughness v2 (2607.13371; revision); soil-moisture 10 m estimation (2612.18136; estimation, not downscaling); GitHub-only repos without papers (danushkumar1827/evapotranspiration_downscaling, isaacrobert33/solaris-climate-downscaling, sirzhou000-lab/China-AHF-Temporal-Downscaling-code, LinkStater/Downscale); LGlawion/ClimateAR-PTI is code for the already-listed "Beyond Resolution" (2611.27641). Earth2Studio still 1.0.0. CorrFlow: repo got a "Version 2" push on 2026-12-14 (12:22 Asia/Shanghai) but still no matching arXiv entry found. Note: arXiv listing pages (/list/*/new and /recent) still showed the Tue 2026-12-15 announcement as latest at check time (Wed 2026-12-16 ~10:30 Asia/Shanghai); the two added papers were found via arXiv search sorted by announcement date and confirmed on their abs pages. Sep–Oct 2026 backfill candidates remain pending. Method: arXiv listing/search/RSS pages + abs/HTML pages + GitHub search via gh + HTTP checks (agy failed: "Your current account is not eligible for Antigravity, because it is not currently available in your location").

## 2026-12-13 — Incremental sweep (post 2026-12-10)
Added **1** verified paper (arXiv abs + HTML HTTP 200; no public code found):
- Towards Global 1 km, 1 hr Precipitation Data with Diffusion-Based Data Assimilation [[arXiv:2612.14729](https://arxiv.org/abs/2612.14729)] — EDM2 conditional diffusion prior for ~800 m hourly precip over CONUS from coarse MSWEP, steered at inference by sparse observations via score-based data assimilation; announced 2026-12-10, placed under Diffusion & Generative and Hydrology.

Skipped: LOB-SR smartphone generative SR (2612.15991; computer vision); urban weather/air-quality station forecasting (2612.16758; not downscaling); Nigeria km-scale exposure proxy (2612.15499; geospatial screening, not downscaling); GitHub-only repos without papers (std-kabil/weather-downscaling-typhoon-forecasting, vennalarishivardhanreddy/terrain-physics-monsoon-downscaling, maryam-asadi-coder/spategan-era5-precipitation-downscaling); YonganZhang/SphereClimate-10 (dataset + spherical generative downscaling repo, "Target Journal: Scientific Data", only a figshare DOI, no arXiv/paper page verified — revisit if published). Earth2Studio still 1.0.0. CorrFlow still has no matching arXiv entry. arXiv listings run through Fri 2026-12-11 (weekend submissions appear Mon 12-14). Sep–Oct 2026 backfill candidates remain pending. Method: arXiv listing/search pages + GitHub search via gh + HTTP checks (agy not used this run).

## 2026-12-10 — Incremental sweep (post 2026-12-07)
Added **1** verified paper (arXiv abs HTTP 200; no public code found):
- Affine-process temporal disaggregation [[arXiv:2612.12599](https://arxiv.org/abs/2612.12599)] — statistical temporal downscaling (hourly temperature / wind speed, Clermont-Ferrand) conditioned on time averages; placed under Classical & Statistical.

Skipped: MARIA/WILMA Mediterranean wave hindcast (2612.08305; dynamical ERA5 downscaling, focus on marine climate services); new GitHub repos without papers (e.g. Hackathon IA PUCP 2026 GFS-to-WRF Cordillera Blanca projects; Hjy-pri/TopoTC-U-Net created 2026-12-10). Earth2Studio still 1.0.0. CorrFlow still has no matching arXiv entry. Sep–Oct 2026 backfill candidates remain pending. Method: arXiv search pages + HTTP checks (export API 429; agy not used this run).

## 2026-12-07 — Incremental sweep (post 2026-12-04)
Added **1** verified paper (arXiv abs reachable; code repo HTTP 200):
- TG-PFT [[arXiv:2612.06336](https://arxiv.org/abs/2612.06336)] + [code](https://github.com/WilliamLUO0/TG-PFT) — topography-guided progressive focused transformer for hydrodynamic flood map downscaling (Gisborne, NZ; x2–x16); placed under Hydrology. Addresses the "flood-oriented DL downscaling with code" gap.

Earth2Studio still 1.0.0 (no newer tag). CorrFlow still has no matching arXiv entry. Sep–Oct 2026 backfill candidates (12-01 list) remain pending. Method: arXiv listing/search pages + HTTP checks (agy not used this run).

## 2026-12-04 — Incremental sweep (post 2026-12-01)
Added **3** verified papers (arXiv abs HTTP 200; no public code repos found):
- Vernier [[arXiv:2611.39922](https://arxiv.org/abs/2611.39922)] — station-supervised bias correction + downscaling of 3 km HRRR (T2m, dew point, 10 m wind) to 100 m with coherent ensembles.
- Machine Learning for Climate Downscaling in CORDEX [[arXiv:2611.40450](https://arxiv.org/abs/2611.40450)] — CORDEX ML Task Force review/position paper (terminology, CORDEX-ML-Bench 40-model intercomparison, open challenges).
- Resolution-enhanced Arctic sea-ice record [[arXiv:2612.04572](https://arxiv.org/abs/2612.04572)] — generative SSM/I → AMSR-like brightness-temperature downscaling back to 1987 (cryosphere RS; placed under Remote Sensing).

Earth2Studio still 1.0.0 (latest release 2026-11-18 22:01 UTC). CorrFlow still has no matching arXiv entry. Sep–Oct 2026 backfill candidates listed on 12-01 remain pending. Method: lightweight arXiv API + GitHub search + HTTP checks (agy not used this run).

## 2026-12-01 — Incremental sweep (post 2026-11-28)
Added **3** verified papers (abs HTTP 200; code repos HTTP 200 where listed):
- Spatial transferability of ML downscaling (Paris, 2.2 km → 300 m T2m) [[arXiv:2611.37369](https://arxiv.org/abs/2611.37369)] — no public code found.
- MERRA-Flow [[arXiv:2611.34971](https://arxiv.org/abs/2611.34971)] + [code](https://github.com/afahadabdullah/MERRA21C-ML) — conditional flow matching GEOS-FP → 3 km CONUS multivariate incl. precipitation.
- ClimDiT / ClimDiT-RF (Canary Islands) [[arXiv:2611.34967](https://arxiv.org/abs/2611.34967)] + [code](https://github.com/marcosesgonz/ClimDiT-downscaling) — latent diffusion vs rectified flow, ERA5 → ROCIO+_CAN Tmax/Tmin/precip.

Earth2Studio still v1.0.0 (latest release 2026-11-18 22:01 UTC). CorrFlow still has no matching arXiv entry. Gap noted: several Sep–Oct 2026 arXiv downscaling papers (e.g. 2610.02611, 2609.40140, 2610.01579, 2609.39833 RainAtlas, 2610.03757, 2609.29383) are not yet in the list — candidates for a backfill pass. Method: lightweight arXiv API + HTTP checks (agy not used this run).

## 2026-11-28 — Incremental sweep (post 2026-11-25)
Added **1** verified paper (abs + code HTTP 200):
- BridgeSRDA [[arXiv:2611.33720](https://arxiv.org/abs/2611.33720)] + [code](https://github.com/Pranithhazard/BridgeSRDA) — probabilistic super-resolution data assimilation with forecast-informed stochastic interpolants; idealized 3D quasi-geostrophic flow only (no real reanalysis yet), ensembles underdispersed per the authors.

Earth2Studio still v1.0.0 (latest release 2026-11-18 22:01 UTC). CorrFlow repo description now reads “One-step residual flow matching for probabilistic precipitation downscaling: Accuracy, dispersion and cost”, but no matching arXiv entry found yet. Skipped: CV/medical/game super-resolution papers; GitHub-only student/coursework downscaling repos without a paper. Method: lightweight arXiv API + GitHub search + HTTP checks (agy not used this run).

## 2026-11-25 — Incremental sweep (post 2026-11-22)
Added **2** verified papers (abs HTTP 200; MUNDO code HTTP 200):
- Beyond Resolution (inference-time parameterized temporal consistency) [[arXiv:2611.27641](https://arxiv.org/abs/2611.27641)] — noise-conditioned teacher-forcing on a diffusion U-Net GCM→RCM downscaler; one inference noise parameter interpolates between autoregressive and per-timestep independent sampling. Hourly Europe AWI-CM1 (1°) → ICON (0.11°, regridded to 0.25°) for precipitation and T2m; AR rollouts up to six months show no progressive degradation, and AR better preserves daily precip maxima. Authors state code will be released upon publication; no public repo verified this run.
- MUNDO [[arXiv:2611.30868](https://arxiv.org/abs/2611.30868)] + [code](https://github.com/dataymeric/mundo) — multiresolution generative temporal downscaling with a null-space parameterization that enforces exact observation consistency in one network evaluation (interpolation and disaggregation). Evaluated on Lorenz-96, 2D physical systems, and multivariate ERA5 over Europe.

No new Earth2Studio stable release after v1.0.0 (1.1.0a0 is unreleased). CorrFlow still has no verified arXiv ID (2610.24750 is a different CorrFlow paper). Left on the optional backlog (older than this window): CEDDAR [[DOI](https://doi.org/10.5194/egusphere-2026-1139)] + [code](https://github.com/TheaQG/CEDDAR) (EGUsphere 2026-03-09; no arXiv); scale-adaptive joint spatiotemporal SR [[arXiv:2604.21903](https://arxiv.org/abs/2604.21903)] (v1 April 2026; v2 2026-11-19) + [code](https://github.com/mdefez/Precipitation_Dowscaling). Method: lightweight arXiv API + WebSearch + HTTP checks (agy not used this run).

## 2026-11-22 — Incremental sweep (post 2026-11-16)
Added **1** verified paper (abs + code HTTP 200) and noted Earth2Studio **v1.0.0**:
- PC-RF (Physics-Constrained Rectified Flow) [[arXiv:2611.22283](https://arxiv.org/abs/2611.22283)] [[AIAS+ 2026]] + [code](https://github.com/arunshar/pc-rf) — conditional rectified-flow climate downscaler with physics penalties and an inference projection (non-negativity + domain-mean mass) on ERA5. The paper reports the projection certifies NVR/MCE; penalties add no separable perceptual gain vs RF-base. Code README documents known issues (wrong ERA5 divergence operator; no included checkpoints).
- Earth2Studio **v1.0.0** ([release 2026-11-18 22:01 UTC](https://github.com/NVIDIA/earth2studio/releases/tag/1.0.0); PyPI 1.0.0) — general release with breaking xarray interfaces; CorrDiff ERA5-HRRR is `DomainAdaptable` (`with_region` subdomain inference). Existing CorrDiffEra5Hrrr / CorrDiff CMIP6→ERA5 source and docs links still HTTP 200.

The 2026-11-19 scheduled run did not land a commit; this sweep covers 2026-11-16–11-22. CorrFlow still has no verified arXiv ID. Skipped as out of scope or not a statistical downscaling methods paper: MAGIC GRACE DA [[arXiv:2611.15421](https://arxiv.org/abs/2611.15421)] (already skipped 11-16); PARDIG precipitation estimation [[arXiv:2611.13941](https://arxiv.org/abs/2611.13941)]; PECAN distributed hydrologic modeling [[arXiv:2611.13346](https://arxiv.org/abs/2611.13346)]; One2N recursive forecast-resolution refinement [[arXiv:2611.12249](https://arxiv.org/abs/2611.12249)] (submitted 2026-11-09; forecasting, not listed here); CV/video uses of the word “downscaling”. Method: lightweight arXiv API + GitHub/PyPI/docs HTTP checks (agy not used this run).

## 2026-11-16 — Incremental sweep (post 2026-11-13)
Added **1** verified paper (abs HTTP 200):
- Hybrid ML-analog downscaling of unprecedented climate extremes [[arXiv:2611.15284](https://arxiv.org/abs/2611.15284)] — EnScale generative RCM emulation + analog matching for GCM ensemble-boosted heatwaves (Paris / Western Europe). Related EnScale method [[arXiv:2509.26258](https://arxiv.org/abs/2509.26258)] [[code](https://github.com/m-schillinger/enscale)] (HTTP 200) is cited in the note; not added as a separate historical entry this run.

No new Earth2Studio release after v0.20.0; CorrFlow still has no verified arXiv ID. Skipped as out of scope or unverified as a methods paper: MAGIC GRACE DA [[arXiv:2611.15421](https://arxiv.org/abs/2611.15421)]; CARM EO SR risk masks [[arXiv:2611.06151](https://arxiv.org/abs/2611.06151)]; RATSIFT solar temporal downscaling [[arXiv:2611.03738](https://arxiv.org/abs/2611.03738)]; GitHub-only IGARSS 2027 TWS downscaling [granger-prior-tws-downscaling](https://github.com/BOUTAYEBAnasse/granger-prior-tws-downscaling) (no arXiv/DOI yet). Method: lightweight arXiv API + GitHub search + HTTP checks (agy not used this run).

## 2026-11-13 — Incremental sweep (post 2026-11-10)
Added **2** verified papers (all abs/GitHub HTTP 200):
- PROLA [[arXiv:2611.11318](https://arxiv.org/abs/2611.11318)] [[NeurIPS 2026]] + [code](https://github.com/yms020615/PROLA) — predictive spatiotemporal weather downscaling (PEFT)
- Spatially varying quantile downscaling of Spain summer Tmax [[arXiv:2611.12677](https://arxiv.org/abs/2611.12677)]

No new Earth2Studio release after v0.20.0; CorrFlow still has no verified arXiv ID. Method: lightweight arXiv API + GitHub search + HTTP checks (agy not used this run).

## 2026-11-10 — Incremental sweep (post 2026-11-07)
Added **4** verified late-Oct 2026 papers (missed in the 11-07 sweep; all abs/GitHub/DOI HTTP 200) and official Earth2Studio CorrDiff model links:
- Operator-Aware Posterior Sampling [[arXiv:2610.39592](https://arxiv.org/abs/2610.39592)] + [code](https://github.com/CarloSaccardi/operator-aware-weather-downscaling)
- CD-FFM likelihood functional flow matching [[arXiv:2610.33482](https://arxiv.org/abs/2610.33482)] + [code](https://github.com/Holmes-Alan/CD-FFM)
- Spherical Physics-informed Neural Operator [[arXiv:2610.24708](https://arxiv.org/abs/2610.24708)] [[DOI](https://doi.org/10.24963/ijcai.2026/734)] (IJCAI 2026)
- ERA5→IMERG daily precip over West Africa [[arXiv:2610.16816](https://arxiv.org/abs/2610.16816)]
- Earth2Studio v0.20.0 (2026-10-29): [CorrDiffEra5Hrrr](https://nvidia.github.io/earth2studio/main/modules/generated/models/dx/CorrDiffEra5Hrrr/) (distilled ERA5→3 km HRRR) and [CorrDiff CMIP6→ERA5](https://huggingface.co/nvidia/corrdiff-cmip6-era5)

No core weather/hydro downscaling papers with new arXiv IDs announced 2026-11-07–11-10 were found (2611.03925 is a TC dataset, not a downscaling method). Method: lightweight arXiv API + WebSearch + HTTP checks (agy not used this run).

## 2026-11-07 — Incremental sweep (post 2026-11-05)
Added **7** verified entries (all abs/GitHub HTTP 200):
- PrecipCorrDiff [[arXiv:2610.19994](https://arxiv.org/abs/2610.19994)] — CorrDiff-style IMD precip
- SwAIther-Precip [[arXiv:2605.16163](https://arxiv.org/abs/2605.16163)] — AIFS→km Switzerland precip
- CPMGEM-hourly [[arXiv:2610.26145](https://arxiv.org/abs/2610.26145)] — video diffusion hourly precip
- Foundation-conditioned precip diffusion [[arXiv:2608.25858](https://arxiv.org/abs/2608.25858)] — Prithvi WxC
- Flow matching convective-scale precip [[arXiv:2606.00281](https://arxiv.org/abs/2606.00281)] + [mo-flow-sg](https://github.com/mo-tomaswetherell/mo-flow-sg)
- CorrFlow residual flow matching [[SIMOGroup/CorrFlow](https://github.com/SIMOGroup/CorrFlow)] (no arXiv yet)
- Multivariate monthly→daily diffusion [[arXiv:2610.19885](https://arxiv.org/abs/2610.19885)]

Method: lightweight WebSearch + arXiv/GitHub HTTP checks (agy not used this run).

## 2026-11-05 — Milan Janosov RS downscaling list
Imported all **12/12** spatial-downscaling items from [Milan’s Substack](https://milanjanosov.substack.com/p/10-papers-and-resources-on-spatial) / [X](https://x.com/milan_janosov/status/2112440683835310405) into README section *Remote Sensing Spatial Downscaling* +  (DOI/arXiv/GitHub verified; LinkedIn shortlinks resolved via titles).

## 2026-11-05 — HF AIFS downscaler blog
Extracted **4 formal papers** from References + compressed tutorial (U-Net residual ensemble, ERA5→CERRA, fair CRPS) into README *Tutorials* section; linked code/model/demo/stations. WeatherNext 3 noted as related mention only.