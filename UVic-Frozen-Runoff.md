### `therm.f`

```f90
          hice3 = hice(i,j,index)

...

!-----------------------------------------------------------------------
!           LDW: add IS frozen runoff as sea ice
!-----------------------------------------------------------------------
! ericnote: dh is added to hice, so in units m???
!               and runfrz is in units cm/s
              dh = dh + runfrz(i,j) * dts
! end ericmod

!             adjust ocean fluxes for ice growth or melt
              dhflxi = dh
            endif

...

!           update ice and snow thickness
            hice3 = hice(i,j,index) + dh

...

!-----------------------------------------------------------------------
!         shuffle time levels
!-----------------------------------------------------------------------
          hice(i,j,1) = hice(i,j,2)
          hice(i,j,2) = hice3


```