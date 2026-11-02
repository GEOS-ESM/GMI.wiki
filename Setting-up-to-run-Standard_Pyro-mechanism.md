## 1) Compile with the option  -gmi_mechanism Standard_Pyro
## 2) Run gmichem_setup as usual, and then in the experiment:
## 3) Edit RC/GMI_GridComp.rc
     do_StratPyroHetChem: T
## 4) Add these lines to a collection in HISTORY.rc
                              'CA.brSAREA'    , 'CA.br'         , 'BR_SAREA',
                              'CA.brREFF'     , 'CA.br'         , 'BR_REFF',
## 5) Provide pyro point source emissions in RC/AMIP/CA2G_instance_CA.br.rc, for example:
      point_emissions_srcfilen: /discover/nobackup/sdas2/point_sources/pyrocb_brc.%y4%m2%d2.rc
## 6) To see the effects: run the model for days in which there are pyro emissions



