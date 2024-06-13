## `rivmodel.f`

```f90
      real icemsk(imt,jmt)
!     ice mask = 1 (no ice) = 0 (ice)
!     only in southern hemisphere to exclude precip over
!     Antarctica
      icemsk(:,:) = 1.0
      do j=2,int(jmt/2)
        do i=2,imtm1
          icemsk(i,j) = (1.-aicel(i,j,2))
        enddo
      enddo

!-----------------------------------------------------------------------
!     sum (area integral) the precip over each basin
!-----------------------------------------------------------------------

      psum(:) = 0.0
      do j=2,jmtm1
        do i=2,imtm1
          n = nriv(i,j)
          !ericmod sep20_2023, removing AIS runoff
          !ericmod oct26_2023, ON/OFF switch for AIS runoff
          !if (n .ne. 0) then                    !AIS runoff ON
c          if (n .ne. 0 .and. n .ne. 61) then     !AIS runoff OFF
          if (n .ne. 0) then
c            psum(n) = sbc(i,j,iro)*dxt(i)*cst(j)*dyt(j) + psum(n)
            psum(n) = sbc(i,j,iro)*dxt(i)*cst(j)*dyt(j)*icemsk(i,j)
     &              + psum(n)
          endif
        enddo
      enddo
 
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

## `embm.f`

```f90
          if (tmsk(i,j) .ge. 0.5) then
            flux(i,j,isat) = flux(i,j,isat) + dts*(dnswr(i,j)
     &                     - uplwr(i,j) - upltnt(i,j) - upsens(i,j))
            flux(i,j,ishum) = flux(i,j,ishum) + dts*(precip(i,j)
     &                      - evap(i,j))
          elseif (land_map(i,j) .ne. 0) then
            sbc(i,j,iat) = sbc(i,j,iat) + dts*(at(i,j,2,1)
     &                   - elev(i,j)*rlapse)
     &                   - hicel(i,j,2)*rlapse
            sbc(i,j,irh) = sbc(i,j,irh) + dts*rh(i,j)
            sbc(i,j,iaws) = sbc(i,j,iaws) + dts*sbc(i,j,iws)
            sbc(i,j,iswr) = sbc(i,j,iswr) + dts*dnswr(i,j)
            sbc(i,j,ipr) = sbc(i,j,ipr) + dts*precip(i,j)
            if (psno(i,j) .ge. 0.) then
              sbc(i,j,ips) = sbc(i,j,ips) + dts*psno(i,j)
              sbc(i,j,ipr) = sbc(i,j,ipr) - dts*psno(i,j)
            endif
          else
            sbc(i,j,iro) = sbc(i,j,iro) + dts*runoff(i,j)
          endif
```

## `fluxes.f`

```f90
!-----------------------------------------------------------------------
!         update soilm and allocate surplus soil moisture to runoff
!-----------------------------------------------------------------------
          if (tmsk(i,j) .lt. 0.5 .and. land_map(i,j) .eq. 0) then
            flux(i,j,ishum) = flux(i,j,ishum) - precip(i,j) + psno(i,j)
            soiltemp = soilm(i,j,2)
            soilm(i,j,2) = soilm(i,j,lf) - dts*flux(i,j,ishum)
            soilm(i,j,2) = max(c0, soilm(i,j,2))
            soilm(i,j,1) = soiltemp
            if (soilm(i,j,2) .gt. soilmax) then
              runoff(i,j) = (soilm(i,j,2) - soilmax)/dts
              soilm(i,j,2) = soilmax
            else
              runoff(i,j) = c0
            endif
          endif
        enddo
      enddo
```

## `setmtlm.f`

```f90
!----------------------------------------------------------------------
!     Create the VEG_INDEX array of land points with each type
!----------------------------------------------------------------------
      L = 0
      land_map(:,:) = 0
      LAND_PTS = 0
      LAND_INDEX(:) = 0
      do j=jsp1,jem1
        do i=isp1,iem1
          if (kmt(i,j) .le. klmax) then
            L = L + 1
            if (aicel(i,j,2) .lt. 0.5 .and. tmsk(i,j) .lt. 0.5) then
              land_map(i,j) = L
              LAND_PTS = LAND_PTS + 1
              LAND_INDEX(LAND_PTS) = L
            endif
          endif
        enddo
      enddo
```
