### `gosbc.f`

```f90
!-----------------------------------------------------------------------
!     zero diagnostic for river discharge and call river model
!-----------------------------------------------------------------------
      disch(:,:) = 0.
      call rivmodel
      globaldisch = 0.
      do j=jsp1,jem1
        do i=isp1,iem1
          if (kmt(i,j) .ne. 0.) then
            globaldisch = globaldisch + disch(i,j)*dxt(i)*dyt(j)*cst(j)
          endif
        enddo
      enddo
```

### `rivmodel.f`

```f90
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

### `embmio.f`

```f90
     subroutine embmout (is, ie, js, je) ...
...
        call ta_embm_tavg (is, ie, js, je, 2)
...
        call embm_tavg_out (fname, is, ie, js, je, imt, jmt, nat, ncat ...
     &,   mapat, ta_at, sat, ta_precip, ta_evap, ta_disch, ta_vflux ...)

...
      subroutine ta_embm_tavg (is, ie, js, je, iflag)
...
        rntatsa = 1./float(ntatsa)
...
      elseif (iflag .eq. 2 .and. ntatsa .ne. 0) then

```

### `embm_tavg.f`

```f90
      subroutine embm_tavg_out (fname, ids, ide, jds, jde, imt, jmt, nat ...
     &,                         precip, evap, disch, )

...

!-----------------------------------------------------------------------
!     write 3d data (x,y,t)
!-----------------------------------------------------------------------
...
      tmpij(ils:ile,jls:jle) = disch(ils:ile,jls:jle)
      call putvara ('F_rivdis', iou, ln, ib, ic, tmpij, p1, c0)

```

