### `therm.f`

`runfrz`, `dh`, and `hice`/`hice3` code

```f90
      subroutine therm  (is, ie, js, je)

...

          hice3 = hice(i,j,index)

...

          elseif (tmsk(i,j) .ge. 0.5) then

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

...

!-----------------------------------------------------------------------
!     set boundary conditions
!-----------------------------------------------------------------------
      call embmbc (hice(1,1,2))
```


`dhflxi` code

```f90
      subroutine therm  (is, ie, js, je)

...

      ff = rhoice*flice
      ffs = rhosno*flice

...

!-----------------------------------------------------------------------
!             calculate total change in snow volume on land
!             allocate snowmelt to flux for input to bucket
!-----------------------------------------------------------------------

              flux(i,j,ishum) = flux(i,j,ishum) + dhs*rhosno/dts

...

!-----------------------------------------------------------------------
!           adjust fluxes to the ocean due to ice melt or growth
!-----------------------------------------------------------------------
            if (addflxa) then
              flux(i,j,isat) = flux(i,j,isat) + ff*dhflxi + ffs*dhflxs
              flux(i,j,ishum) = flux(i,j,ishum) - rhoice*dhflxi
     &                        - rhosno*dhflxs
            endif
```

`dhflxi` is a variable that deals with ocean flux, specifically it looks like it's the sea-ice thickness. `isat`is the 'index for surface air temperature' and `ishum` is the 'index for surface specific humidity' (`atm.h`). I think `dhflxs` is a snow flux? 

`flice` is the 'latent heat of fusion of ice (cm2 s-2)', `rhoice` is the 'ice density (g cm-3)', `rhosno` is the 'snow density (g cm-3)' (`cembm.h`)


### `gosbc.f`

```f90
      fs = -socn/atatm

...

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

Reads in runfrz, doesn't do any unit conversions (`c1` and `co` don't multiply or add/subtract anything), saves variable to `runfrz`, reads in if rivers.nc file exists.