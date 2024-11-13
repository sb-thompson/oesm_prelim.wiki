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

### `gosbc.f`

```f90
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
```

### `rivmodel.f`

```f90
! ericnote, this is the orig vs i had for runfrz, not sure why
!        call getvara ('runfrz', iou, imt*jmt, ib, ic, runfrz, c1, c0)
        call getvara ('runfrz', iou, imtm2*jmtm2, ib, ic, tmpij, c1, c0)
        wdar(2:imtm1,2:jmtm1) = tmpij(1:imtm2,1:jmtm2)
        call embmbc (wdar)
        runfrz(:,:) = wdar(:,:)
```