## `iceclimgcm.F`

### Correction Itself!
```f90
          zdt = rlapse*(togobs(i,j)-togctl(i,j))
          do im=1,nmon
            tmon(im,i,j) = tmon(im,i,j)
     *                   + tmonobs(im,i,j)-tmonctl(im,i,j)
     *                   + zdt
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

###


