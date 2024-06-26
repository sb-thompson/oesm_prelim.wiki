## `iceocean.F`

```f90
      subroutine calving (h, hs, fedge, hedge, maskwater,
     *                    budgsnow, budgevap, budgrain,
     *                    budgmelt, baseperc, basefrml, oceanmelt,
     *                    budgall,  ubal,     vbal,
```

```f90
!>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
! Set calvice for ice shelf points
!>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>

#if defined (CALVDAMAGE)

          if (maskcalv(i,j).ge.1) then ! all floating ice
...
!           as -budgall in icectl, no zfedge, no facemelt:
            zmdot = - (   budgsnow(i,j) - budgevap(i,j)
     *                  + budgrain(i,j) - baseperc(i,j) + basefrml(i,j)
     *                  - oceanmelt(i,j) )
```

So are the mass loss terms (including `budgevap`, which is set to `emon` after the ice PDD model runs) used to calculate calving, and that's why we get weird ice shelf behavior when there is not evaporation? 



