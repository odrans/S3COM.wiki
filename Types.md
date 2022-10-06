# type_rttov_atm

**Description:** Pointer array containing the atmospheric description useful for running RTTOV.

**Using this type:** `rttov_atm` (points to `model` but used for smaller number of profiles)

| Variable | Dimensions | Units | Description | Comments |
| ---- | ---------- | ----- | ----------- | ------- |
| `npoints` | - | - | Number of profiles in atmospheric model |
| `nlevels` | - | - | Number of vertical levels in atmospheric model | 
| `nlayers` | - | - | Number of layers in atmospheric model (nlevels - 1) |
| `lat` | npoints | $\degree \mathrm{N}$ | Surface skin temperature | -90° to 90° |
| `lon` | npoints | $\degree \mathrm{E}$| Surface skin temperature | 0° - 360° |
| `t_skin` | npoints | $\mathrm{K}$ | Surface skin temperature | 
| `h_surf` | npoints | $\mathrm{km}$ | Elevation |
| `p_surf` | npoints | $\mathrm{hPa}$ | Surface pressure |
| `u_surf` | npoints | $\mathrm{m}~\mathrm{s}^{-1}$ | 10-m zonal wind |
| `v_surf` | npoints | $\mathrm{m}~\mathrm{s}^{-1}$ | 10-m medional wind |
| `t2m` | npoints |  K | 2-m air temperature |
| q2m | npoints |  kg/kg | 2-m water pressure |
| lsmask | npoints | - | Surface type | land = 0; sea = 1; seaice = 2 |
| p | npoints, nlevels | hPa | Pressure levels | 
| z | npoints, nlevels | m | Height levels | Not used in RTTOV |
| t | npoints, nlevels | hPa | Temperature on levels |
| q | npoints, nlevels | kg/kg | Water vapour on levels |
| o3 | npoints, nlevels | kg/kg | Ozone concentration on levels |
| co2 | npoints, nlevels | kg/kg | $\mathrm{CO}_2$ concentration on levels |
| ch4 | npoints, nlevels | kg/kg | $\mathrm{CH}_4$ concentration on levels |
| n2o | npoints, nlevels | kg/kg | $\mathrm{N}_2\mathrm{O}$ concentration on levels |
| so2 | npoints, nlevels | kg/kg | $\mathrm{SO}_2$ concentration on levels |
| co  | npoints, nlevels | kg/kg | $\mathrm{CO}$ concentration on levels |
| tca | npoints, nlayers | - | Cloud fraction |
| iwc | npoints, nlayers | kg/m3 | Ice Water Content |
| lwc | npoints, nlayers | kg/m3 | Liquid Water Content | Not used in RTTOV |
| reff | npoints, nlayers | microns | Cloud droplet effective radius |
| cdnc | npoints, nlayers | #/m3 | Cloud droplet number concentration | Not used in RTTOV |

<details>
  <summary> <b>Click for Fortran code</b> </summary>
Found in xx

```Fortran
  type type_rttov_atm
     integer, pointer :: &
          npoints,      & ! Number of profiles to simulate
          nlevels,      & ! Number of levels
          nlayers         ! Number of layers
     real(wp), dimension(:), pointer :: &
          lat,          & ! Latitude
          lon,          & ! Longitude
          t_skin,       & ! Surface skin temperature
          h_surf,       & ! Surface height
          p_surf,       & ! Surface pressure
          u_surf,       & ! U component of surface wind
          v_surf,       & ! V component of surface wind
          t2m,          & ! 2 m Temperature
          q2m,          & ! 2 m Specific humidity
          lsmask        & ! land-sea mask
     real(wp), dimension(:,:), pointer :: &
          p,            & ! Pressure @ model levels
          z,            & ! Height @ model levels
          ph,           & ! Pressure @ model half levels
          t,            & ! Temperature 
          q               ! Specific humidity
     real(wp), dimension(:,:), pointer :: &
          tca,          & ! Cloud fraction
          iwc,          & ! ice water content
          lwc,          & ! liquid water content
          reff,         & ! droplet effective radius
          cdnc          & ! cloud droplet number concentration

```
<\details>