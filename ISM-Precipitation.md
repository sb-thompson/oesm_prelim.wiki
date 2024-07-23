## Overview

The ice model (in its coupled form) takes precipitation from UVic and (as best as I can remember) splits it to rain and snow with a hard-coded ratio.

## `iceclimall.F`

```f90
      subroutine surfmodel3 (ta, pa,
...
!     degree-day coefficients (kg/m2/deg C day):
      parameter (ratsno = 3.5, ratice = 8.16) ! Ritz, CD, 1997
!     parameter (ratsno = 3.0, ratice = 8.0)  ! default
!     parameter (ratsno = 3.5, ratice = 10.0)  ! RD
      parameter (rhosno = 250.)  ! snow density, kg/m3
...
!          Zero annual accumulators

        araina = 0. ! annual rainfall (kg/m2)
        asnowa = 0. ! annual snowfall (kg/m2)
...
!         diurnal+synoptic, degree_day (erf):
          call degree_day (dtimed, ta(k), pdd, qdd,  tmelt, sdt)
...
!         raa is rainfall, sna is snowfall:
          raa = (1.-qdd) * pa(k)*1000./(365.*86400.)  ! m/yr to kg/m2/s
          sna =     qdd  * pa(k)*1000./(365.*86400.)  ! m/yr to kg/m2/s
...
!            Increment annual snowfall, rainfall (kg/m2)

          araina = araina + dtimed*raa
          asnowa = asnowa + dtimed*sna
...
!        Transfer to budg* for ice model, converting flux units 

      budgsnow = asnowa*.001                          ! kg/m2/yr to m/yr
      budgrain = araina*.001                          ! kg/m2/yr to m/yr
```