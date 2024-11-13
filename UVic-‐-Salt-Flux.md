### `rivmodel.F`

```f90
      subroutine rivmodel

...

!-----------------------------------------------------------------------
!     calculate discharge for each discharge point in each basin
!     and add it to the fresh water flux
!-----------------------------------------------------------------------

      do j=2,jmtm1
        do i=2,imtm1
          n = ndis(i,j)
          if (n .ne. 0) then
            disch(i,j) = psum(n)*wdar(i,j)
            sbc(i,j,isflx) = sbc(i,j,isflx) -socn*psum(n)*wdar(i,j)
! ericmod (dawei), adding fwf term (below 5 lines)
          ! LDW: add freshwater flux (fwf [g / cm**2 / s], read from
          ! rivers.nc)
! ericnote disch is in units kg/m2/s, so to convert from g/cm2:
!       g/cm2*(100cm/m)**2*(1kg/1000g) = 10 kg/m2
            disch(i,j) = disch(i,j) + runliq(i,j)
            sbc(i,j,isflx) = sbc(i,j,isflx) -socn*runliq(i,j)
!            print*,runliq(i,j)
! end ericmod
          endif
        enddo
      enddo
      call setbcx (sbc(1,1,isflx), imt, jmt)
```

`isflx` = salt flux

### `gosbc.f`

```f90
      subroutine gosbc (is, ie, js, je)

      fs = -socn/atatm

!-----------------------------------------------------------------------
!     calculate average net fluxes. convert heat flux to cal/cm**2/s
!     from kW/m**2 and fresh water flux (cm/s) to an apparent salt
!     flux (g/cm**2/s) using global ocean average salinity, socn
!-----------------------------------------------------------------------

      do j=2,jmtm1
        do i=2,imtm1
          if (tmsk(i,j) .ge. 0.5) then
            sbc(i,j,ihflx) = sbc(i,j,ihflx) + fh*flux(i,j,isat)
     &                      *icemsk(i,j)
!           add virtual fluxes of salinity
            sbc(i,j,isflx) = sbc(i,j,isflx) + fs*flux(i,j,ishum)
     &                      *icemsk(i,j)

          else
            sbc(i,j,ihflx) = 0.
            sbc(i,j,isflx) = 0.
          endif
          if (umsk(i,j) .ge. 0.5) then
            sbc(i,j,itaux) = f1*flux(i,j,nat+1)
            sbc(i,j,itauy) = f1*flux(i,j,nat+2)
          else
            sbc(i,j,itaux) = 0.
            sbc(i,j,itauy) = 0.
          endif
        enddo
      enddo
```

`ishum` = index for surface specific humidity

`icemsk` = Antarctic ice mask, removes AIS

`tmsk` = Ocean mask
