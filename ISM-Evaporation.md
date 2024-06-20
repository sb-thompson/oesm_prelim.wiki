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

