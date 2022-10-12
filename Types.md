# type_icon

**Description:** Containing the atmospheric quantities extract from ICON (directly or post-processe)

| Variable    | Dimensions       | Units                          | Description                         | ICON variable  | Comments                         |
|-------------|------------------|--------------------------------|-------------------------------------|----------------|----------------------------------|
| `nlat`      |                  |                                |                                     |                |                                  |
| `nlon`      |                  |                                |                                     |                |                                  |
| `height`    |                  |                                |                                     |                |                                  |
| `mode`      |                  |                                | Type of horizontal grid coordinates |                | 1: track, 2: lon-lat, 3: lat-lon |
| `nlevels`   |                  |                                |                                     |                |                                  |
| `npoints`   |                  |                                |                                     |                |                                  |
| `lat`       | npoints          | $\degree \mathrm{N}$           | Latitude                            | `lat`          | -90° to 90°                      |
| `lon`       | npoints          | $\degree \mathrm{E}$           | Longitude                           | `lon`          | 0° - 360°                        |
| `lat_orig`  | npoints          | $\degree \mathrm{N}$           | Original latitude                   | `lat`          | -90° to 90°                      |
| `lon_orig`  | npoints          | $\degree \mathrm{E}$           | Original longitude                  | `lon`          | 0° - 360°                        |
| `orography` | npoints          | $\mathrm{m}$                   | Elevation                           | `topography_c` |                                  |
| `landmask`  | npoints          | -                              | Surface type                        | `FR_LAND`      |                                  |
| `skt`       | npoints          | $\mathrm{K}$                   | Surface skin temperature            | `t_s`          |                                  |
| `psfc`      | npoints          | $\mathrm{Pa}$                  | Surface pressure                    | `ps`           |                                  |
| `t2m`       | npoints          | $\mathrm{K}$                   | 2m temperature                      | `tas`          |                                  |
| `q2m`       | npoints          | $\mathrm{kg}~\mathrm{kg}^{-1}$ | 2m specific water vapor content     | `huss`         |                                  |
| `u_wind`    | npoints          | $\mathrm{m}~\mathrm{s}^{-1}$   | U-component of wind                 | `u_10m`        |                                  |
| `v_wind`    | npoints          | $\mathrm{m}~\mathrm{s}^{-1}$   | V-component of wind                 | `v_10m`        |                                  |
| `p`         | npoints, nlayers | $\mathrm{Pa}$                  | Model pressure levels               | `pres`         |                                  |
| `z`         | npoints, nlayers | $\mathrm{m}$                   | Model level height                  | `z_mc`         |                                  |
| `zh`        | npoints, nlevels | $\mathrm{m}$                   | Model level height at half-levels   | `z_ifc`        |                                  |
| `t`         | npoints, nlayers | $\mathrm{K}$                   | Temperature                         | `ta`           |                                  |
| `q`         | npoints, nlayers | $\mathrm{kg}~\mathrm{kg}^{-1}$ | Specific humidity                   | `hus`          |                                  |
| `tca`       | npoints, nlayers | -                              | Total cloud fraction                | `clc`          |                                  |
| `clw`       | npoints, nlayers | $\mathrm{kg}~\mathrm{kg}^{-1}$ | Specific cloud water content        | `clw`          |                                  |
| `cli`       | npoints, nlayers | $\mathrm{kg}~\mathrm{kg}^{-1}$ | Specific cloud ice content          | `cli`          |                                  |
| `qnc`       | npoints, nlayers | $\mathrm{m}^{-3}$              | Cloud droplet number concentration  | `qnc`          |                                  |
| `qr`        | npoints, nlayers | $\mathrm{kg}~\mathrm{kg}^{-1}$ | Rain mixing ratio                   | `qr`           |                                  |
| `qs`        | npoints, nlayers | $\mathrm{kg}~\mathrm{kg}^{-1}$ | Snow mixing ratio                   | `qs`           |                                  |
| `dz`        | npoints, nlayers | $\mathrm{m}$                   | Layer thickness                     |                |                                  |
| `rho`       | npoints, nlayers | $\mathrm{kg}~\mathrm{m}^{-3}$  | Moist air density                   |                |                                  |
| `tv`        | npoints, nlayers | $\mathrm{K}$                   | Virtual temperature                 |                |                                  |
| `lwc`       | npoints, nlayers | $\mathrm{kg}~\mathrm{m}^{-3}$  | Liquid water content                |                |                                  |
| `iwc`       | npoints, nlayers | $\mathrm{kg}~\mathrm{m}^{-3}$  | Ice water content                   |                |                                  |
| `cdnc`      | npoints, nlayers | $\mathrm{m}^{-3}$              | Cloud droplet number concentration  |                |                                  |
| `Reff`      | npoints, nlayers | $\mu \mathrm{m}$               | Cloud droplet effective radius      |                |                                  |

<details>
<summary> <b>Click for Fortran code</b> </summary>

Found in xx

```Fortran
  TYPE type_icon
     INTEGER(KIND=4) :: &
          nlevels, &
          npoints, &
          nlat, &
          nlon, &
          mode
     INTEGER(KIND=4), DIMENSION(:), ALLOCATABLE :: &
          height ! height index
     REAL(wp), DIMENSION(:), ALLOCATABLE :: &
          lon_orig,                           & !Longitude that won't be regridded (degrees east)
          lat_orig,                           & !Latitude  that won't be regridded (degress north)
          lon,                                & !Longitude (degrees east)
          lat,                                & !Latitude (degress north)
          orography,                          & !Surface height
          landmask,                           & !Land/sea mask (0/1)
          psfc,                               & !Surface pressure (Pa)
          skt,                                & !Skin temperature (K)
          t2m,                                & !2m temperature (K)
          q2m,                                & !2m specific water vapor content (kg/kg)
          u_wind,                             & !U-component of wind (m/s)
          v_wind                                !V-component of wind (m/s)
     REAL(wp), DIMENSION(:,:), ALLOCATABLE :: &
          p,                                    & !Model pressure levels (pa)
          z,                                    & !Model level height (m)
          zh,                                   & !Model level height at half-levels (m)
          t,                                    & !Temperature (K)
          q,                                    & !Specific humidity (kg/kg)
          tca,                                  & !Total cloud fraction (0-1)
          clw,                                  & !Specific cloud water content (kg/kg)
          cli,                                  & !Specific cloud ice content (kg/kg)
          qnc,                                  & !Cloud droplet number concentration (particules/kg)
          qr,                                   & !Rain mixing ratio (kg/kg)
          qs,                                   & !Snow mixing ratio (kg/kg)
          dz,                                   & !Layer thickness (m)
          rho,                                  & !Air density used for liquid clouds (kg/m3)
          tv,                                   & !Virtual temperature (K)
          lwc,                                  & !Liquid water content (kg/m3)
          iwc,                                  & !Ice water content (kg/m3)
          cdnc,                                 & !Cloud droplet number concentration (1/m3)
          Reff                                    !Cloud liquid water effective radius (m)
```
</details>


# type_model

**Description:** Containing the physical description of the atmospheric model (read from inputs)

**Using this type:** `model` 

| Variable      | Dimensions       | Units                            | Description                                      | RTTOV | Comments    |
|---------------|------------------|----------------------------------|--------------------------------------------------|-------|-------------|
| `npoints`     | -                | -                                | Number of profiles                               |       |             |
| `nlevels`     | -                | -                                | Number of vertical levels in profile             |       |             |
| `nlayers`     | -                | -                                | Number of vertical layers in profile             |       | nlevels - 1 |
| `nlat`        | -                | -                                | Number of latitude bins in grid                  |       |             |
| `nlon`        | -                | -                                | Number of longitude bins in grid                 |       |             |
| `mode`        | -                | -                                | Type of input grid                               |       |             |
| `date`        | 3                | -                                | Day, Month, Year                                 |       |             |
| `time`        | 3                | -                                | Hour, Minute, Second                             |       |             |
| `lat`         | npoints          | $\degree \mathrm{N}$             | Latitude                                         |       | -90° to 90° |
| `lon`         | npoints          | $\degree \mathrm{E}$             | Longitude                                        |       | 0° - 360°   |
| `lat_orig`    | npoints          | $\degree \mathrm{N}$             | Original latitude (if regridded)                 | :x:   | -90° to 90° |
| `lon_orig`    | npoints          | $\degree \mathrm{E}$             | Original longitude (if regridded)                | :x:   | 0° - 360°   |
| `skt`         | npoints          | $\mathrm{K}$                     | Surface skin temperature                         |       |             |
| `orography`   | npoints          | $\mathrm{km}$                    | Elevation                                        |       |             |
| `psfc`        | npoints          | $\mathrm{hPa}$                   | Surface pressure                                 |       |             |
| `u_wind`      | npoints          | $\mathrm{m}~\mathrm{s}^{-1}$     | 10-m zonal wind                                  |       |             |
| `v_wind`      | npoints          | $\mathrm{m}~\mathrm{s}^{-1}$     | 10-m medional wind                               |       |             |
| `t2m`         | npoints          | $\mathrm{K}$                     | 2-m air temperature                              |       |             |
| `q2m`         | npoints          | $\mathrm{kg}~\mathrm{kg}^{-1}$   | 2-m water pressure                               |       |             |
| `landmask`    | npoints          | -                                | Surface type                                     |       |             |
| `sunzenangle` | npoints          | $\degree \mathrm{S}$ from zenith | Solar zenith angle                               |       |             |
| `sunazangle`  | npoints          | $\degree \mathrm{E}$ from North  | Solar azimuth angle                              |       |             |
| `p`           | npoints, nlevels | $\mathrm{hPa}$                   | Pressure levels                                  |       |             |
| `z`           | npoints, nlevels | $\mathrm{m}$                     | Height levels                                    | :x:   |             |
| `dz`          | npoints, nlayer  | $\mathrm{m}$                     | Size of height levels                            | :x:   |             |
| `zh`          | npoints, nlevels | $\mathrm{m}$                     | Height at half levels                            | :x:   |             |
| `t`           | npoints, nlevels | $\mathrm{K}$                     | Temperature on levels                            |       |             |
| `q`           | npoints, nlevels | $\mathrm{kg}~\mathrm{kg}^{-1}$   | Water vapour on levels                           |       |             |
| `o3`          | npoints, nlevels | $\mathrm{kg}~\mathrm{kg}^{-1}$   | Ozone concentration on levels                    |       |             |
| `co2`         | npoints, nlevels | $\mathrm{kg}~\mathrm{kg}^{-1}$   | $\mathrm{CO}_2$ concentration on levels          |       |             |
| `ch4`         | npoints, nlevels | $\mathrm{kg}~\mathrm{kg}^{-1}$   | $\mathrm{CH}_4$ concentration on levels          |       |             |
| `n2o`         | npoints, nlevels | $\mathrm{kg}~\mathrm{kg}^{-1}$   | $\mathrm{N}_2\mathrm{O}$ concentration on levels |       |             |
| `so2`         | npoints, nlevels | $\mathrm{kg}~\mathrm{kg}^{-1}$   | $\mathrm{SO}_2$ concentration on levels          |       |             |
| `co`          | npoints, nlevels | $\mathrm{kg}~\mathrm{kg}^{-1}$   | $\mathrm{CO}$ concentration on levels            |       |             |
| `tca`         | npoints, nlayers | -                                | Cloud fraction                                   |       |             |
| `iwc`         | npoints, nlayers | $\mathrm{kg}~\mathrm{m}^{-3}$    | Ice Water Content                                |       |             |
| `lwc`         | npoints, nlayers | $\mathrm{kg}~\mathrm{m}^{-3}$    | Liquid Water Content                             | :x:   |             |
| `reff`        | npoints, nlayers | $\mu \mathrm{m}$                 | Cloud droplet effective radius                   |       |             |
| `cdnc`        | npoints, nlayers | $\mathrm{m}^{-3}$                | Cloud droplet number concentration               | :x:   |             |
| `qnc`         | npoints, nlayers | $\mathrm{m}^{-3}$                | Cloud droplet number concentration               | :x:   |             |
| `qr`          | npoints, nlayers | $\mathrm{kg}~\mathrm{kg}^{-1}$   | Rain mass mixing ratio                           | :x:   |             |
| `qs`          | npoints, nlayers | $\mathrm{kg}~\mathrm{kg}^{-1}$   | Snow mass mixing ratio                           | :x:   |             |


<details>
  <summary> <b>Click for Fortran code</b> </summary>

Found in xx

```Fortran
  TYPE type_model
     INTEGER(KIND=4) :: &
          Nlevels, Npoints, Nlat, Nlon, mode !Dimensions
     INTEGER(KIND=4), DIMENSION(:), ALLOCATABLE :: &
          height
     REAL(wp), DIMENSION(:), ALLOCATABLE :: &
          lon_orig,                           & !Longitude that won't be regridded (degrees east)
          lat_orig,                           & !Latitude  that won't be regridded (degress north)
          lon,                                & !Longitude (degrees east)
          lat,                                & !Latitude (degress north)
          orography,                          & !Surface height
          landmask,                           & !Land/sea mask (0/1)
          psfc,                               & !Surface pressure (Pa)
          skt,                                & !Skin temperature (K)
          t2m,                                & !2m temperature (K)
          q2m,                                & !2m specific water vapor content (kg/kg)
          u_wind,                             & !U-component of wind (m/s)
          v_wind                                !V-component of wind (m/s)
     REAL(wp), DIMENSION(:,:), ALLOCATABLE :: &
          co2,                                & !Carbon dioxide
          ch4,                                & !Methane
          n2o,                                & !n2o
          so2,                                & !so2
          co,                                 & !Carbon monoxide
          p,                                  & !Model pressure levels (pa)
          z,                                  & !Model level height (m)
          zh,                                 & !Model level height at half-levels (m)
          dz,                                 & !Layer thickness (m)
          t,                                  & !Temperature (K)
          sh,                                 & !Specific humidity (kg/kg)
          tca,                                & !Total cloud fraction (0-1)
          qnc,                                & !Cloud droplet number concentration (particules/kg)
          qr,                                 & !Rain mixing ratio (kg/kg)
          qs,                                 & !Snow mixing ratio (kg/kg)
          lwc,                                & !Liquid water content (kg/m3)
          iwc,                                & !Ice water content (kg/m3)
          cdnc,                               & !Cloud droplet number concentration (1/m3)
          Reff                                  !Cloud liquid water effective radius (m)
 END TYPE type_model

```
</details>


# type_rttov_atm

**Description:** Pointer array containing the physical description of the atmospheric model necessary to run RTTOV.

**Using this type:** `rttov_atm` (points to `model` but used for smaller number of profiles)

| Variable    | Dimensions       | Units                          | Description                                      | Comments                      |
|-------------|------------------|--------------------------------|--------------------------------------------------|-------------------------------|
| `idx_start` | -                | -                              | Starting index for profile                       | Used for subsetting           |
| `idx_end`   | -                | -                              | Ending index for subset profile                  |                               |
| `npoints`   | -                | -                              | Number of profiles                               | idx_end - idx_start + 1       |
| `nlevels`   | -                | -                              | Number of vertical levels in profile             |                               |
| `nlayers`   | -                | -                              | Number of vertical layers in profile             | nlevels - 1                   |
| `lat`       | npoints          | $\degree \mathrm{N}$           | Latitude                                         | -90° to 90°                   |
| `lon`       | npoints          | $\degree \mathrm{E}$           | Longitude                                        | 0° - 360°                     |
| `t_skin`    | npoints          | $\mathrm{K}$                   | Surface skin temperature                         |                               |
| `h_surf`    | npoints          | $\mathrm{km}$                  | Elevation                                        |                               |
| `p_surf`    | npoints          | $\mathrm{hPa}$                 | Surface pressure                                 |                               |
| `u_surf`    | npoints          | $\mathrm{m}~\mathrm{s}^{-1}$   | 10-m zonal wind                                  |                               |
| `v_surf`    | npoints          | $\mathrm{m}~\mathrm{s}^{-1}$   | 10-m medional wind                               |                               |
| `t2m`       | npoints          | $\mathrm{K}$                   | 2-m air temperature                              |                               |
| `q2m`       | npoints          | $\mathrm{kg}~\mathrm{kg}^{-1}$ | 2-m water pressure                               |                               |
| `lsmask`    | npoints          | -                              | Surface type                                     | land = 0; sea = 1; seaice = 2 |
| `p`         | npoints, nlevels | $\mathrm{hPa}$                 | Pressure levels                                  |                               |
| `z`         | npoints, nlevels | $\mathrm{m}$                   | Height levels                                    | Not used in RTTOV             |
| `t`         | npoints, nlevels | $\mathrm{hPa}$                 | Temperature on levels                            |                               |
| `q`         | npoints, nlevels | $\mathrm{kg}~\mathrm{kg}^{-1}$ | Water vapour on levels                           |                               |
| `o3`        | npoints, nlevels | $\mathrm{kg}~\mathrm{kg}^{-1}$ | Ozone concentration on levels                    |                               |
| `co2`       | npoints, nlevels | $\mathrm{kg}~\mathrm{kg}^{-1}$ | $\mathrm{CO}_2$ concentration on levels          |                               |
| `ch4`       | npoints, nlevels | $\mathrm{kg}~\mathrm{kg}^{-1}$ | $\mathrm{CH}_4$ concentration on levels          |                               |
| `n2o`       | npoints, nlevels | $\mathrm{kg}~\mathrm{kg}^{-1}$ | $\mathrm{N}_2\mathrm{O}$ concentration on levels |                               |
| `so2`       | npoints, nlevels | $\mathrm{kg}~\mathrm{kg}^{-1}$ | $\mathrm{SO}_2$ concentration on levels          |                               |
| `co`        | npoints, nlevels | $\mathrm{kg}~\mathrm{kg}^{-1}$ | $\mathrm{CO}$ concentration on levels            |                               |
| `tca`       | npoints, nlayers | -                              | Cloud fraction                                   |                               |
| `iwc`       | npoints, nlayers | $\mathrm{kg}~\mathrm{m}^{-3}$  | Ice Water Content                                |                               |
| `lwc`       | npoints, nlayers | $\mathrm{kg}~\mathrm{m}^{-3}$  | Liquid Water Content                             | Not used in RTTOV             |
| `reff`      | npoints, nlayers | $\mu \mathrm{m}$               | Cloud droplet effective radius                   |                               |
| `cdnc`      | npoints, nlayers | $\mathrm{m}^{-3}$              | Cloud droplet number concentration               | Not used in RTTOV             |


<details>
  <summary> <b>Click for Fortran code</b> </summary>

Found in xx

```Fortran
  type type_rttov_atm
     integer, pointer :: &
          npoints,       & ! Number of profiles to simulate
          nlevels,       & ! Number of levels
          nlayers,       & ! Number of layers
          idx_start,     & ! Starting index for subset profile
          idx_end          ! Ending index for subset profile
     real(wp), dimension(:), pointer :: &
          lat,          & ! Latitude
          lon,          & ! Longitude
          t_skin,       & ! Surface skin temperature
          h_surf,       & ! Surface height
          p_surf,       & ! Surface pressure
          u_surf,       & ! U component of surface wind
          v_surf,       & ! V component of surface wind
          t2m,          & ! 2-m Temperature
          q2m,          & ! 2-m Specific humidity
          lsmask          ! land-sea mask
     real(wp), dimension(:,:), pointer :: &
          p,            & ! Pressure @ model levels
          z,            & ! Height @ model levels
          t,            & ! Temperature
          q,            & ! Specific humidity
          o3,           & ! Ozone
          co2,          & ! Carbon dioxide
          ch4,          & ! Methane
          n2o,          & ! n2o
          so2,          & ! so2
          co,           & ! Carbon monoxide
          tca,          & ! Cloud fraction
          iwc,          & ! ice water content
          lwc,          & ! liquid water content
          reff,         & ! droplet effective radius
          cdnc            ! cloud droplet number concentration
  end type type_rttov_atm
```
<\details>
