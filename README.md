![alt text](zFig01.png)

<br>
<br>

This repository provides certain data products based on:
- **Paper:** Malhan & Bailer-Jones (2027)
- **arXiv:** https://arxiv.org/abs/2612.23146

<br>
<br>
<b><ins>Gaia DR4 Mock Stellar Catalogue (publicly available)</ins></b>

- `_read_me.pdf`: Provides the description of this catalogue

- `p01m_to_bulk_download_GDR4mock_from_GAVO.py`: To bulk download the catalogue from GAVO [https://dc.g-vo.org/GaiaDR4mock][https://dc.g-vo.org/GaiaDR4mock] [https://dc.g-vo.org/browse/dr4mock/q] [http://dc.g-vo.org/dr4mock/q/dl/static/]. 

- `p01n_to_download_GDR4mock_from_GAVO.txt`: To download a few .fits files from GAVO

- `p01o_to_ADQL_download_GDR4mock_from_GAVO.ipynb`: To ADQL query from GAVO

- `p01p_to_pyVO_download_GDR4mock.ipynb`: To use pyVO 
  
- `zFig01.png`: This figure is taken from the above mentioned paper


<br>
<br>
<b><ins>Priors (publicly available)</ins></b>

- `zFile04b_priors_edsd_ggd.fits`: This file provides two types of distance priors, based on **EDSD** and **GGD** models, both constrained using the `Gaia DR4 mock stellar catalogue`. This file contains the following columns.
   
`healpix_id`                         : healpixel id

`glon`, `glat`                       : Galactic longitude and latitude corresponding to the healpixel

`Gmag_GDR4_q0.998`                   : Stars brighter than G<`Gmag_GDR4_q0.998` are used to fit the models

`edsd_L`                             : fitted $L$ parameter of the EDSD model 

`r_edsd_50`, `r_edsd_16`, `r_edsd_84`: 50, 16, and 84 quantiles of the fitted EDSD model

`ggd_alpha`, `ggd_beta`, `ggd_L`     : fitted ($\alpha, \beta, L$) parameters of the GGD model

`r_ggd_50`, `r_ggd_16`, `r_ggd_84`   : 50, 16, and 84 quantiles of the fitted GGD model
