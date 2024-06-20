See ISM Climate processing for reading in `emon` from ` subroutine climate_gcm(...)` in `iceclimgcm.F`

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

```f90
!     do also for evap,melt, assuming treatments above yield liq equiv: 
      budgevap = budgevap * (1000./rhoice)
      budgmelt = budgmelt * (1000./rhoice)
```

From here it calls a `surfmodelX` subroutine (also found in `iceclimall.F`). The `surfmodel` subroutines do seem to set budgevap equal to 0, so I can't quite figure out where it might be used. Maybe while it's still in `emon` form?

