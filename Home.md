# Bienvenido a la práctica de la validación de las simulaciones atmosféricas
Este es el contexto de São Paulo (San Pablo), Brasil. Tanto meteorológicas como químicas, las simulaciones atmosféricas abarcaron el periodo desde el 27 de agosto hasta el 14 de setiembre de 2024, incluyendo tres días de *spin-up*. Como informaron los medios, en los primeros días de setiembre de 2024 se registraron incendios intensos que afectaron la calidad del aire en São Paulo. 

<img width="550" height="400" alt="image" src="https://github.com/user-attachments/assets/c2a54ef2-b16f-4f40-ada8-3fce1561a052" />
<img width="550" height="400" alt="image" src="https://github.com/user-attachments/assets/461e7f9b-aa85-47cb-b362-3808a2d021a5" />

Las concentraciones registradas en las estaciones superaron los estándares de calidad del aire recomendados por la Organización Mundial de la Salud. Por lo tanto, la salud de las personas se ve bastante afectada por la exposición a la contaminación del aire. 

Dado que este escenario no se había estudiado antes, se empezaron a procesar primero las emisiones sectoriales, excepto las generadas por las quemas. Por ello, probablemente observará simulaciones subestimadas de los contaminantes.

## Emisiones atmosféricas
Posterior a la configuración espacial del modelo Weather Research and Forecasting (WRF), se crearon los archivos de emisiones mediante el programa `anthro_emiss`, disponible en [WRF-Chem-Preprocessing-Tools](https://github.com/NCAR/WRF-Chem-Preprocessing-Tools/tree/main). Este programa procesó los archivos de emisiones en formato netCDF del inventario global [EDGAR-HTAPv3](https://edgar.jrc.ec.europa.eu/dataset_htap_v3), el cual cubre las emisiones por sectores antrópicos: navíos, aviación, energía, industria, transporte, residencial, residuos y agricultura. El programa requiere un *namelist* [anthro_emiss_CR2.mozcart.inp](https://github.com/adelgadop/Cap_Mon_Calidad_Aire_CR2/blob/main/namelists/anthro_emiss_CR2.mozcart.inp) para extraer la información y adecuarla a la estructura del modelo WRF-Chem y del mecanismo químico (MOZART-GOCART).

```bash
&CONTROL
 anthro_dir          = '/p1-sto-amanan/dados_compartilhados/emis/htap_wrfchem_training'
 wrf_dir             = '/home/alejandro/WRF4.5/test/em_real'
 src_file_prefix     = 'edgar_HTAPv3_2018_'
 domains             = 2
 src_file_suffix     = '.nc'
 src_names           = 'CO(28)','NOx(30)','SO2(64)','NH3(17)', 'NMVOC(100)',
                       'PM10(1)','PM2.5(1)'
 sub_categories      = 'road_exh','road_res'
 cat_var_prefix      = ''
 serial_output       = .false.
 start_output_time   = '2018-04-01_00:00'
 data_yrs_offset     =  0
 emissions_zdim_stag = 1
 emis_map          = 'SO2      -> SO2',
                     'CO       -> CO',
                     'NO       -> 0.9*NOx',
                     'NO2      -> 0.1*NOx',
                     'NH3      -> NH3',
                     'C2H4     -> 0.080*NMVOC', 
                     'C2H6     -> 0.050*NMVOC', 
                     'C3H6     -> 0.050*NMVOC', 
                     'C3H8     -> 0.060*NMVOC', 
                     'BIGALK   -> 0.250*NMVOC',
                     'MEK      -> 0.030*NMVOC',
                     'TOLUENE  -> 0.055*NMVOC',
                     'HCHO     -> 0.070*NMVOC',
                     'CH3CHO   -> 0.100*NMVOC',
                     'CH3OH    -> 0.001*NMVOC',
                     'KET      -> 0.051*NMVOC',
                     'CH3COCH3 -> 0.020*NMVOC',
                     'CH3COOH  -> 0.001*NMVOC',
                     'EC(a)    -> 0.204*PM2.5', !(avi+.09*ind+others+10.0*road_exh+20.0*road_res)',
                     'OC(a)    -> 0.458*PM2.5', !(avi+.09*ind+others+10.0*road_exh+20.0*road_res)',
                     'PM_25(a) -> 0.338*PM2.5', !(avi+.09*ind+others+10.0*road_exh+20.0*road_res)',
                     'PM_10(a) -> 0.700*PM10'
/
```

Para el modelo CMAQ, se han corregido las emisiones de MP2.5 del inventario EDGAR-HTAPv3 para São Paulo considerando que el sector transporte contribuye con un 65% frente al sector industrial (10%) en la región metropolitana de São Paulo. Las emisiones asimiladas por el modelo [CMAQv5.5](https://github.com/USEPA/CMAQ) se procesaron con el programa [SMOKE v5.0](https://www.cmascenter.org/smoke/).  A diferencia del procesamiento de emisiones para el modelo WRF-Chem, en CMAQ se consideró una especiación química que incluye isoprenos, benceno y xílenos por sector antrópico. No obstante, siendo este el primer intento de simulación, se recomienda revisar una mejor especiación basada en estudios previos, según el mecanismo disponible en el modelo.

Cabe resaltar que, para ambos modelos, no se incluyeron fuentes de emisión de las quemas, lo cual constituye la principal diferencia respecto de lo observado. No obstante, ambos modelos incluyen emisiones biogénicas del modelo MEGAN. 

Las recomendaciones del libro *Training materials and best practices for chemical weather/Air quality*, capítulo 9 *Model Evaluation* resaltan lo siguiente para la validación de las simulaciones atmosféricas:
1. Entender la disponibilidad de las observaciones registradas en el área de estudio.
2. Entender las variables de los archivos de salida del modelo y establecer los protocolos de evaluación y criterios para las especies químicas objeto de estudio.
3. Seleccionar los métodos de evaluación del modelo, tales como la evaluación espaciotemporal y el programa para facilitar el análisis por parte del investigador.

## Pasos para correr las rutinas
Acceder al servidor Leftraru, por ejemplo, en mi caso `ssh -p 4603 -Y student67@leftraru.nlhpc.cl` (importante la **Y**) y para descargar la práctica escribir en la terminal (línea por línea):

```bash
git clone https://github.com/adelgadop/Cap_Mon_Calidad_Aire_CR2.git CR2
cd CR2
cp -as "/home/courses/student67/CR2/data" .
```
El proyecto está organizado de la siguiente manera:
```
├── data
│   ├── cmaqout
│   ├── geo_d02_roads.shp
│   └── wrfchemout
├── figs
├── namelists
├── post
└── scripts
```
`data` está reservado para el instructor porque ocupa más espacio por contener las salidas de los modelos WRF-Chem (wrfchemout) y CMAQ (cmaqout). Ustedes tendrán un `data` con los archivos vinculados a la información original ubicada en `/home/courses/student67/CR2/data`. En `figs` se guardarán las figuras generadas al ejecutar las rutinas (scripts). En `namelists` hay algunos archivos clave que usé para configurar los modelos, principalmente los del WRF-Chem. El directorio `post` es la carpeta que almacena la información procesada por las rutinas y genera archivos procesados para que otras rutinas puedan ejecutarse con facilidad.

En el directorio `scripts` se encuentran las rutinas; por favor, ubíquese en él escribiendo en la terminal `cd scripts`. Dentro del directorio encontrará lo siguiente:

```
scripts
├── download_CETESB.py     -> Para descargar observaciones de las estaciones de la CETESB
├── map_domain_salem.py    -> Para crear una figura del dominio del modelo usando el paquete salem de Python
├── metsim.py              -> Para procesar el archivo meteorológico original de la estación Mirante 
├── plot_aq_modelos.py     -> Para crear figuras de series temporales que comparan las simulaciones con observaciones
├── plotcmaq.py            -> Funciones para procesar salidas del modelo CMAQ
├── plot_maps.py           -> Crea mapas de concentración usando las salidas del CMAQ y WRF-Chem
├── plot_met.py            -> Crea la figura de las variables meteorológicas comparadas con las observaciones
├── plotwrf.py             -> Contiene funciones para procesar las salidas del modelo WRF-Chem
├── qualar.py              -> Contiene funciones para descargar las observaciones del CETESB
├── run_combine_CR2.csh    -> Para preprocesar los archivos de salida del CMAQ
├── run_mcip_cmaq_CR2.csh  -> Rutina de CMAQ que preprocesa archivos meteorológicos del WRF para el CMAQ
├── run_writesite_CR2.csh  -> Rutina de CMAQ que sirve para extraer simulaciones según ubicación de las estaciones
└── stats.py               -> Rutina de Python para calcular métricas estadísticas
```

Verifique si está en el directorio `CR2` usando el comando `pwd` en la terminal; si no es así, por favor, diríjase a él. Escriba también `module load miniconda`, luego `conda activate monet`. Por favor, indiquen al instructor si han clonado el proyecto en sus computadoras y si ya han activado el ambiente de conda (`conda activate monet`). En caso no se pueda activar el ambiente `monet`, escribir lo siguiente en la terminal para instalar el ambiente:

```
conda env create -f environment.yml
```

Luego de la instalación, intente activarlo nuevamente escribiendo `conda activate monet`. Avise al instructor si lo consiguió; en la terminal debe aparecer algo semejante a `(monet) [student67@leftraru1 CR2]$ `.

# Evaluación de las simulaciones meteorológicas para São Paulo
Antes de evaluar las simulaciones de todas las estaciones con registros disponibles, conviene preguntarse si la estación cumple con los protocolos de instalación de la Organización Meteorológica Mundial (OMM) para su ubicación. En el área de dominio del modelo tenemos la estación del Instituto Meteorológico (INMET), llamada São Paulo - Mirante - SP (A701), disponible en https://mapas.inmet.gov.br, cuyos registros fueron descargados y procesados para esta práctica. La estación cumple con el protocolo de ubicación de estaciones meteorológicas:

<img width="386" height="291" alt="image" src="https://github.com/user-attachments/assets/363ebadf-c3e7-4053-bd33-4b365dc7ffff" />

Diríjase al directorio `CR2/scripts`; recuerde que puede usar el comando `cd CR2/scripts` si está en `~` (home). Luego escriba línea por línea lo siguiente:

```bash
ipython
%run plot_met.py
```

También revise los archivos `met_all` y `met_stats`. Este último incluye las métricas estadísticas. Revise si los valores de las métricas estadísticas cumplen con los benchmarks sugeridos en la tabla de abajo. 

<img width="792" height="531" alt="image" src="https://github.com/user-attachments/assets/27320580-733a-4cc5-bf6e-6ee93d9e06b9" />

Al ejecutar la rutina, se habrá creado la figura `metplot.png` (ver más abajo). También puede verificar si este archivo fue creado escribiendo en la terminal `ll -h ../figs/`. 

<img width="779" height="680" alt="image" src="https://github.com/user-attachments/assets/9a095bb9-0327-4d51-a662-e1e35efd2c12" />

# Evaluación de las simulaciones químicas generadas por los modelos WRF-Chem y CMAQ
Luego, si ya está ubicado en el directorio `scripts` y en `ipython`, escriba `%run plot_aq_modelos.py`. Luego escriba `obs` (observaciones), `wrf_obs_df`, `cmaq_obs_df` y finalmente `df` que son las estadísticas del desempeño de las primeras simulaciones de los modelos. Si desea ver las estadísticas por contaminante escriba lo siguiente (línea por línea):

```
df.xs('o3', level=0).dropna()
df.xs('pm2_5', level=0).dropna()
df.xs('no2', level=0).dropna()
df.xs('co', level=0).dropna()
```

Las estaciones de calidad del aire de Osasco y Pinheiros (códigos 120 y 99) están ubicadas en áreas urbanas y cerca de vías vehiculares. Si desea ver las estadísticas para estas estaciones, escriba, línea por línea:

```
df.xs(120, level=1).T
df.xs(99, level=1).T
```
Como verá, las emisiones totales están subestimadas o las simulaciones meteorológicas no son consistentes con la realidad. ¿Usted qué opina? Cuéntale al instructor lo que piensa. Compare las métricas con los benchmarks sugeridos por [Emery et al. (2017)](https://www.tandfonline.com/doi/full/10.1080/10962247.2016.1265027):

<img width="923" height="412" alt="image" src="https://github.com/user-attachments/assets/c8207077-3347-4916-af74-1d752808ee32" />

Si no puede visualizar las series temporales de comparación entre las simulaciones y las observaciones, escriba en la terminal `ls ../figs/` y verifique si se creó el archivo `comparar_models.png`. 

<img width="858" height="500" alt="image" src="https://github.com/user-attachments/assets/b22034aa-c0e0-4232-93ee-acc14c876666" />

Observe que las simulaciones están subestimadas, especialmente para el ozono. Es decir, el modelo necesita ser mejorado, por ejemplo, en las condiciones iniciales y de frontera de los datos meteorológicos, e incorporar las emisiones de las quemas, para lo cual se puede procesar con otras herramientas fuera del alcance de esta práctica.

Como parte final, vamos a crear mapas de concentración de PM2.5 (salidas de WRF-Chem) y de ozono superficial (salidas de CMAQ). Antes, en otra ventana, acceda al servidor y edite el archivo `plot_maps.py`, usando el comando `vi plot_maps.py`; luego, apriete `i`, todo ello dentro de la carpeta `CR2/scripts`; para guardar, apriete la tecla `esc` y escriba `:wq`. Primero corra la rutina en la otra ventana con acceso a `ipython` y escriba `%run plot_maps.py`. Una vez finalizado, edite la rutina donde `pol = 'o3'` y `avg = '8h'`.

```python
# Namelists -------------------------------------------------------------------
pol = 'PM2.5'  # 'o3'
avg = '24h'    # '8h'

# CMAQ -------------------------------------------------------------------------
pathdir = '../data/cmaqout/'
file = 'COMBINE_ACONC_v55_intel_CR2_BASEv01_20240*.nc'
combine = mio.cmaq.open_mfdataset(pathdir + file)

plot_kws = dict(nqv = 5,
                exag = 5,
                vmin = 10,
                vmax = 40 if pol in ['PM2.5','pm2.5'] else 150,
                levels = 15,
                alpha = .6)

plotcmaq.map(combine, stat= avg, pol= pol,
             set_extent=[-47.1, -46.1, -24.1, -23.1],
             cmap='jet',
             plot_kws=plot_kws,
             shapefiles = [
                           #'../data/geo_d02_roads.shp/edges.shp',
                            '../figs/MunRM07.shp'
                            ],
             pathsavefile = f'../figs/cmaq_{pol}_map.png')

# WRF-Chem ---------------------------------------------------------------------
with open("../data/wrfchemout/wrfchemout_join.pkl", "rb") as f:
    ds = pickle.load(f)

plotwrf.map(ds, pol=pol, stat= avg , cmap = 'jet', plot_kws=plot_kws,
            shapefiles= [
                #'../data/geo_d02_roads.shp/edges.shp',
                         '../figs/MunRM07.shp'],
       set_extent=[-47.1, -46.1, -24.1, -23.1],
       savefig=f'../figs/wrfchem_{pol}_aug_sep2024.png')
```

Verifiquen si fueron creados los archivos `wrfchem_PM2.5_aug_sep2024.png` y `cmaq_PM2.5_map.png` en la carpeta `CR2/figs/`. Si no puede visualizar, aquí mostramos algo similar:

CMAQ
<img width="783" height="571" alt="image" src="https://github.com/user-attachments/assets/18665a37-a252-455b-9ec5-9216ec87e147" />

WRF-Chem
<img width="760" height="556" alt="image" src="https://github.com/user-attachments/assets/04cdd5b2-0cc8-4ce2-8c3a-ee36ac300301" />

Indique por favor al instructor que finalizó la práctica.

# La Yapa (opcional): Crear una figura del dominio del modelo WRF usando `salem`
Primero, activen su ambiente *monet*, ya saben, usando `conda activate monet`. Luego, instale `salem` en la terminal con `pip install salem`. Para más información, recomiendo revisar la página web de [salem](https://salem.readthedocs.io/en/stable/index.html). Lo que vamos a hacer es crear una figura del dominio del modelo WRF, basada en el `namelist.wps`, que sirve para definir la estructura del modelo y preprocesar la información antes de iniciar las simulaciones. 

Ubíquese en el directorio `scripts` (`cd scripts` si está en el directorio `CR2`) y escriba en la terminal `python map_domain_salem.py`. El resultado será una figura del dominio del modelo, tanto padre como ahijado. Revise el namelist.wps.masp:

```bash
&share
 wrf_core = 'ARW',
 max_dom = 2,
 start_date = '2024-08-25_00:00:00', '2024-08-25_00:00:00', 
 end_date   = '2024-09-15_00:00:00', '2024-09-15_00:00:00', 
 opt_output_from_geogrid_path =  '/home/alejandro/projects/CR2/data/geo',
 interval_seconds = 21600
/

&geogrid
 parent_id         =   1,    1,
 parent_grid_ratio =   1,    3,
 i_parent_start    =   1,   20,
 j_parent_start    =   1,   20,
 e_we              = 100,  112,
 e_sn              = 100,  112,
 geog_data_res = 'default', 'default', 
 dx = 9000,
 dy = 9000,
 map_proj = 'lambert', 
 ref_lat   = -22.40,
 ref_lon   = -45.50,
 truelat1  = -20.00,
 truelat2  = -30.00,
 stand_lon = -45.00,
 geog_data_path = '/home/alejandro/data/geog_v4/'
/

&ungrib
 out_format = 'WPS',
 prefix = 'FNL', 
/

&metgrid
 fg_name = 'FNL',      
 io_form_metgrid = 2,
 opt_output_from_metgrid_path = '/home/alejandro/projects/CR2/data/met_em/',
 opt_metgrid_tbl_path         = './metgrid/',
/
```

