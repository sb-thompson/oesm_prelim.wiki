See ISM Climate processing for reading in `emon` from ` subroutine climate_gcm(...)` in `iceclimgcm.F`


## `icectl.F`

```f90
!          Set surface climate, budg[snow,rain,evap,melt], tsurf[i]

        call climate_all (budgsnow, budgrain, budgevap, budgmelt,
     *                    tsurf, tsurfi,
     *                    h, hs, hsbal, hb, maskwater,
     *                    tog, tmon, pmon,
#if defined (LOVECLIP)
     *                    emon, qmon,
```
(Lines 1891-1896) Surface climate variables

```f90
!          Set oceanmelt, facemelt, div, calvice 
...
          call ocean (h, hs, hb, hw, hbal, maskwater,
     *                budgsnow, budgevap, budgrain, 
     *                budgmelt, baseperc, basefrml, 
     *                oceanmelt, facemelt, msector,
     *                budgall, ubal, vbal,
...
!     Set net ice budget for convenient passing to icedyn, output.
```
(Lines 2080-2088)

```f90
            if (maskwater(i,j).eq.0 .and. bedge(i,j).gt.0.) then 
              zfedge = 1. 
            else
              zfedge = fedge(i,j)
            budgall(i,j) = 
     *                 (   budgsnow(i,j) - budgevap(i,j) 
     *                   + budgrain(i,j) - baseperc(i,j) + basefrml(i,j)
     *                   - oceanmelt(i,j)
     *                 ) * zfedge
     *                 - facemelt(i,j)
```

```f90
        call icedyn (h, hs, hb, hbsd, hw, sedim, t,
     *               arhap, s1a0, s1b0, s2a0, s2b0, heath, heatb,
     *               budgall, budgneg, cliffmelt, calvice, crevliq,
```

```f90
        do j=1,ny
          do i=1,nx
            budgall(i,j) = budgall(i,j) - cliffmelt(i,j) - calvice(i,j)
          enddo
        enddo
```

## `iceclimall.F`

```f90
      subroutine climate_all (budgsnow, budgrain, budgevap, budgmelt,
     *                        tsurf, tsurfi,
     *                        h, hs, hsbal, hb, maskwater,
     *                        tog, tmon, pmon,
#if defined (LOVECLIP)
     *                        emon, qmon,
```

```f90
        call climate_gcm (tog, tmon, pmon, h, hs, hsbal,
#  if defined (LOVECLIP)
     *                    emon, qmon,
```

```f90
            call surfbudg (budgsnow(i,j),  budgrain(i,j),
     *                     budgevap(i,j),  budgmelt(i,j),
     *                     tsurf(i,j),     tsurfi(i,j),
     *                     hs(i,j),        tog(i,j),
     *                     tmon(1,i,j),    pmon(1,i,j),
#  if defined (LOVECLIP)
     *                     emon(1,i,j),    qmon(1,i,j),
```

```f90
      subroutine surfbudg (budgsnow,  budgrain,
     *                     budgevap,  budgmelt,
     *                     tsurf,     tsurfi,
     *                     hs,        tog,
     *                     tmon,      pmon,
#if defined (LOVECLIP)
     *                     emon,      qmon,
```

```f90
#  else 
      if (nyear.eq.0) nyear = 2
      call surfmodel3 (                 ! default, as old standard model
#  endif
...
     *                 budgsnow, budgrain, budgmelt, budgevap, 
     *                 hs, tsurf, tsurfi, 
     *                 sdt, nspy, dtimed, nyear, i, j 
     *                 )
```
(lines 1055-1066)

It's AFTER this that the ice-model saves `emon` into `budgevap`. So the PDD calculation doesn't use evaporation, but the model saves `emon` into `budgevap` after it runs the PDD model.

```f90
#if defined (LOVECLIP) 
!     set annual mean evaporation.                               dp 3/23
!     (evap is ignored by all surfmodel[1,2,...], which set budgevap=0).
!     (emon is 0 except LOVECLIM).
!     (nb: For LOVEANOM, evap is not corrected (emonctl not used),
!     becaue there is no available modern observed evap dataset).
      evsurf = 0.
      do m=1,nmon
        evsurf = evsurf + emon(m)*ndaypm(m)/365.
      enddo
      budgevap = evsurf
#endif
```
(lines 1075-1086)

```f90
!     do also for evap,melt, assuming treatments above yield liq equiv: 
      budgevap = budgevap * (1000./rhoice)
      budgmelt = budgmelt * (1000./rhoice)
```

## `iceocean.F`

```f90
#if defined (CALVING)
...
        call calving (h, hs, fedge, hedge, maskwater, 
     *                budgsnow, budgevap, budgrain, 
     *                budgmelt, baseperc, basefrml, oceanmelt, 
     *                budgall,  ubal,     vbal, 
```

## `icedyn.F`

```f90
!        Explicitly apply surface mass balance to ice thickness.
!        cliffmelt and calvice are not yet included in budgall
!        (set/modified in cliffcalc), so appear explicitly here.
...
          h1(i,j) = h1(i,j)
     *            + (budgall(i,j) - cliffmelt(i,j) - calvice(i,j))*dt
        enddo
      enddo

```
(lines 941-955)


