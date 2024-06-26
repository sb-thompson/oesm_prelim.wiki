## `iceclimgcm.F`

### Correction Itself! - Atmospheric Temperature
```f90
          zdt = rlapse*(togobs(i,j)-togctl(i,j))
          do im=1,nmon
            tmon(im,i,j) = tmon(im,i,j)
     *                   + tmonobs(im,i,j)-tmonctl(im,i,j)
     *                   + zdt
```

### Variables

```f90
      dimension
     *  tog(nx,ny),
     *  tmon(nmon,nx,ny),  pmon(nmon,nx,ny),
#if defined (LOVECLIP)
     *  emon(nmon,nx,ny),  qmon(nmon,nx,ny),
...
#if defined (RCMANOM) || defined (LOVEANOM) || defined (CSMANOM)
      dimension
     *  togobs(nx,ny), tmonobs(nmon,nx,ny), pmonobs(nmon,nx,ny),
     *  todrivectl(nlong,nlatg),         togectl(nlong,nlatg),
     *  tadrivectl(nlong,nlatg,nmon),    tagectl(nmon,nlong,nlatg),
     *  prdrivectl(nlong,nlatg,nmon),    prgectl(nmon,nlong,nlatg),
     *  togctl(nx,ny),
     *  tmonctl(nmon,nx,ny),
     *  pmonctl(nmon,nx,ny)
```

### Model

```f90
!^^^^^^^^^^^^^^^^^^^^^^^
#elif defined (LOVECLIP)
!^^^^^^^^^^^^^^^^^^^^^^^
          call readloveclim (todrive(1,1,1,m), 'surfelev', 1)

...

!%%%%%%%%%%%%%%%%%%%%%%%
#elif defined (LOVECLIP)
!%%%%%%%%%%%%%%%%%%%%%%%
          call readloveclim (tadrive(1,1,1,m), 'tair2m',    nmon)
          call readloveclim (prdrive(1,1,1,m), 'precip',    nmon)
          call readloveclim (evdrive(1,1,1,m), 'evap',      nmon)# 
```


```f90
      call domatrix (toge,todrive, facice,facorb,facco2, timeice,1,   1)
      call domatrix (tage,tadrive, facice,facorb,facco2, timeice,nmon,2)
      call domatrix (prge,prdrive, facice,facorb,facco2, timeice,nmon,3)
#if defined (LOVECLIP)
      call domatrix (evge,evdrive, facice,facorb,facco2, timeice,nmon,5)
      call domatrix (qsge,qsdrive, facice,facorb,facco2, timeice,nmon,6)
```

```f90
      call intg2i (toge, nlong, nlatg, tog,
     *             indl, weil, indb, weib, nx, ny, 1)
      call intg2i (tage, nlong, nlatg, tmon,
     *             indl, weil, indb, weib, nx, ny, nmon)
      call intg2i (prge, nlong, nlatg, pmon,
     *             indl, weil, indb, weib, nx, ny, nmon)

#  if defined (LOVECLIP)
      call intg2i (evge, nlong, nlatg, emon, 
     *             indl, weil, indb, weib, nx, ny, nmon)
      call intg2i (qsge, nlong, nlatg, qmon, 
     *             indl, weil, indb, weib, nx, ny, nmon)
```

### Control

```f90
#  elif defined (LOVEANOM)
        call readlovectl (todrivectl, 'surfelev',  1)
        call readlovectl (prdrivectl, 'precip', nmon)
        call readlovectl (evdrivectl, 'evap',   nmon)
        call readlovectl (tadrivectl, 'tair2m', nmon)
```

```f90
            togectl(i,j) = todrivectl(i,j)
            do im=1,nmon
              tagectl(im,i,j) = tadrivectl(i,j,im)
     *                          + tmelt               ! deg C to K 
```

```f90
        call intg2i (togectl, nlong, nlatg, togctl, 
     *               indl, weil, indb, weib, nx, ny, 1)
        call intg2i (tagectl, nlong, nlatg, tmonctl, 
     *               indl, weil, indb, weib, nx, ny, nmon)
        call intg2i (prgectl, nlong, nlatg, pmonctl, 
     *               indl, weil, indb, weib, nx, ny, nmon)
```

### Observations

```f90
        call climate_param (togobs, tmonobs, pmonobs, h, hs, hsbal,
     *                      0., 0., 0.,
     *                      1., 0.)
```
Find `subroutine climate_param(...)` in `iceclimparam.F`

### Correction itself! - Precipitation

```f90
          do im=1,nmon
            zavc = pmonctl(im,i,j)
            zavo = pmonobs(im,i,j)
            zr = zavo / max (zavc, 1.e-6)
            zr = max (.03, min (30., zr))
c            pmon(im,i,j) = pmon(im,i,j) * zr
cAAA no bias correction
c            pmon(im,i,j) = zavo
            if (tlapseprecip.ne.0.) then
              zdt = rlapse*(togobs(i,j)-togctl(i,j))
              pmon(im,i,j) = pmon(im,i,j) * (2.**(zdt/tlapseprecip))
            endif
          enddo
```


## `iceocean.F`

Null values under ice shelves?

### Correction itself!

```f90
        do j=1,ny
          do i=1,nx
            if (work(i,j).ne.vnulla .and. work2(i,j).ne.vnullb)
     *        dtcor(i,j) = work(i,j) - work2(i,j)
          enddo
        enddo
...
!     apply bias correction (anomaly method):
      do j=1,ny
        do i=1,nx
          if (tempocn(i,j).ne.vnull .and. dtcor(i,j).ne.vnull) then
            tempocn(i,j) = tempocn(i,j) + dtcor(i,j)
          endif
        enddo
      enddo

```

### Variables

```f90
      dimension
...
     *  tempocn(nx,ny),
...
      dimension work(nx,ny), work2(nx,ny)
```

### Model

```f90
      call loveclim_ocean_read (tempocn, maskwater, h, hw, vnull,
     *                          0, 0, timeice)
```

```f90
      subroutine loveclim_ocean_read (tempocn, maskwater, h, hw, vnull,
     *                                ifforce, ifctl, timeice)
...
          call readloveclim (tempo, 'tocean', 1)
```

Only reads in one month - ocean temperature is purely a yearly value?

### Control

```f90
        call loveclim_ocean_read (work2, maskwater, h, hw, vnullb,
     *                            1, 1, 0.)
```
The second `1` in the call is defining the `ifctl` parameter (see below), which tells the function to use the `readlovectl1` entry, which is what we use in the `-DLOVEANOM` method.

```f90
      subroutine loveclim_ocean_read (tempocn, maskwater, h, hw, vnull,
     *                                ifforce, ifctl, timeice)
...
          call readlovectl  (tempo, 'tocean', 1)    ! for anomaly method
```

Reads in control ocean information

### Observed

```f90
        call levitus_read (work,  maskwater, vnulla, 1, 0.)
```

```f90
      subroutine levitus_read (tempocn, maskwater,vnull,ifforce,timeice)
...
!     WOA 2009:
      parameter (cf = 'woa09_temperature_annual_1deg.nc')
...
        cfilin = cpathhome(1:lenchr(cpathhome)) //
     *           '/Data_levitus94/' // cf
        rcode = nf_open(cfilin, nf_nowrite, ncid)
```
(Actually seems to use woa instead of levitus, just keeps the name of the function)

## `iceloveclim.F`

```f90
      subroutine readloveclim (arr, cvarin, nmonin)

!     Reads nc file written by Loveclim before each ice model segment 
!     of coupled runs, for one field, returned in arr on LC grid.
!     LC grid is global spectral T21 (nlong=64, nlatg=32). 
!     Netcdf field names (cvarin) are: 
!       surfelev  = surface elevation (m)
!       tair2m    = 2-m surface air temperature (C)
!       precip    = precipitation (m/y liquid equiv)
!       evap      = evaporation (m/y liquid equiv)
!       solarflux = incident downward solar flux (W/m2), sfc or TOA(?)
!       tocean    = ocean temperature at ~400 m depth (C)
!       icefrac   = fraction of LC cell with ice
!       oceanfrac = fraction of LC cell with ocean
!     nmonin = number of months to be read (1 or 12)
!     Null data value is vnull_lc (set in comiceloveclim.h)
```

```f90
      cfile = climfilein
...
      rcode = nf_open(cfile, nf_nowrite, ncid)
```

Does something with gaussian grids here. Oh joy.

```f90
      do im=1,nmonin
        do j=1,nlatg
          do i=1,nlong
            arr(i,j,im) = arrin(i,j,im)
!           protect against precip=0, for anomaly ratios (iceclimgcm.F)
!           (units are m/yr):
            if (cvar.eq.'precip') arr(i,j,im) = max (arr(i,j,im),.001)
          enddo
        enddo
      enddo
```





