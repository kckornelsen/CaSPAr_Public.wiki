The available CaSPAr products are:

1. Global Ensemble Prediction System (GEPS; archived since 06/2017)
2. Global Deterministic Prediction System (GDPS; archived since 06/2017)

GEPS                                 | GDPS
:----------------------------------: | :-----------------------------------:
[[images/test_geps_domain_ECCC.png]] |  [[images/test_gdps_domain_ECCC.png]]

3. Regional Ensemble Prediction System (REPS; archived since 06/2017)
4. Regional Deterministic Prediction System (RDPS; archived since 06/2017)

REPS                                 | RDPS
:----------------------------------: | :-----------------------------------:
[[images/test_reps_domain_ECCC.png]] | [[images/test_rdps_domain_ECCC.png]]

5. Regional Deterministic Reforecast System (RDPS; hourly dataset from 01/2010 to 12/2014)

RDRS                                      | RDRS (not released yet; only precipitation)
:---------------------------------------: | :---------------------------------------:
[[images/test_rdrs_prec_domain_ECCC.png]] | [[images/test_rdrs_temp_domain_ECCC.png]]

6. High-Resolution Deterministic Prediction System (HRDPS; archived since 06/2017)
7. Canadian Land Data Assimilation System (CaLDAS; archived since 06/2017)

HRDPS                                 | CaLDAS
:-----------------------------------: | :-----------------------------------:
[[images/test_hrdps_domain_ECCC.png]] | [[images/test_caldas_domain_ECCC.png]]

8. Canadian Precipitation Analysis- coarse resolution (CaPA_coarse; archived since 09/2012; <a href="https://github.com/kckornelsen/CaSPAr_Public/wiki/literature/technote_capa_rdpa.pdf" download="technote_capa_rdpa.pdf">docu</a>)
9. Canadian Precipitation Analysis- fine resolution experimental (CaPA_fine_exp; archived June 1, 2017 to March 2, 2018)
10. Canadian Precipitation Analysis- fine resolution operational (CaPA_fine; archived since March 3, 2018; <a href="https://github.com/kckornelsen/CaSPAr_Public/wiki/literature/technote_capa_hrdpa.pdf" download="technote_capa_hrdpa.pdf">docu</a>)

CaPA_coarse                                | CaPA_fine_exp / CaPA_fine
:----------------------------------------: | :-----------------------------------:
[[images/test_capacoarse_domain_ECCC.png]] |  [[images/test_capafine_domain_ECCC.png]]


The details of the archived products are given in the table below. Please be aware that these specifications are subject to changes. The presented details are valid between June 2017 and December 2017.

   | Product | Docu | Archived since | Archived until | Forecasted time steps [h]  | Issues | Ensemble size | Number of variables | Resolution | Memory [GB/month] |
   | :------ | :--- | :------------- | :------------- | :------------------------- | :----- | ------------: | ------------------: | ---------: | ----------------: |
   | GEPS        | <a href="https://github.com/kckornelsen/CaSPAr_Public/wiki/literature/tech_specifications_GEPS_5.0.0_e.pdf" download="tech_specifications_GEPS_5.0.0_e.pdf">pdf</a> | 2017-05-23 | today | 1,2,..., 72, 96,..., 384   | 2/day  | 21            | 55                  | ~50.0km    | 4662              |
   | GDPS        | <a href="https://github.com/kckornelsen/CaSPAr_Public/wiki/literature/tech_specifications_GDPS_6.1.0_e.pdf" download="tech_specifications_GDPS_6.1.0_e.pdf">pdf</a> | 2017-05-22 | today | 1,2,..., 144, 147,..., 240 | 2/day  | 1             | 55                  | ~25.0km    | 426               | 
   | REPS        | <a href="https://github.com/kckornelsen/CaSPAr_Public/wiki/literature/technote_reps-240_20180918_e.pdf" download="technote_reps-240_20180918_e.pdf">pdf</a> | 2017-05-23 | today | 1,2,..., 72                | 2/day  | 21            | 52                  | ~15.0km    | 1638              |
   | RDPS        | <a href="https://github.com/kckornelsen/CaSPAr_Public/wiki/literature/tech_specifications_RDPS_6.0.0_e.pdf" download="tech_specifications_RDPS_6.0.0_e.pdf">pdf</a> | 2015-01-01 | today | 1,2,..., 84                | 4/day  | 1             | 55                  | ~10.0km    | 684 
   | RDRS        | | 2010-01-01 | 2014-12-31 | 1,2,..., 24           | 1/day  | 1             | 12                  | ~15.0km    | 5               | 
   | HRDPS       | <a href="https://github.com/kckornelsen/CaSPAr_Public/wiki/literature/technote_hrdps-500_20180918_e.pdf" download="technote_hrdps-500_20180918_e.pdf">pdf</a> | 2017-05-22 | today | 1,2,..., 48                | 4/day  | 1             | 50                  | ~2.5km     | 840               |
   | CaLDAS      | | 2017-05-22 | today | N/A                        | 8/day  | 25            | 14                  | ~2.5km     | 281               | 
   | CaPA_coarse<br>(CaPA-RDPA) | <a href="https://github.com/kckornelsen/CaSPAr_Public/wiki/literature/technote_capa_rdpa-450_e.pdf" download="technote_capa_rdpa-450_e.pdf">pdf</a> | 2012-09-17 | today | N/A                        | 4/day  | 1             | 2                   | ~10.0km    | 1                 |
   | CaPA_fine_exp<br>(CaPA-HRDPA) | <a href="https://github.com/kckornelsen/CaSPAr_Public/wiki/literature/technote_capa_hrdpa-450_e.pdf" download="technote_capa_hrdpa-450_e.pdf">pdf</a> | 2016-06-01 | 2018-03-02 | N/A               | 4/day  | 1             | 2                   | ~2.5km     | 2                 | 
   | CaPA_fine<br>(CaPA-HRDPA)     | <a href="https://github.com/kckornelsen/CaSPAr_Public/wiki/literature/technote_capa_hrdpa-450_e.pdf" download="technote_capa_hrdpa-450_e.pdf">pdf</a>  | 2018-03-03 | today | N/A                    | 4/day  | 1             | 2                   | ~2.5km     | 2                 | 
   