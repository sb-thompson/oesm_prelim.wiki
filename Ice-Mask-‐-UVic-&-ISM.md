### `rivmodel.F`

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
...
            psum(n) = sbc(i,j,iro)*dxt(i)*cst(j)*dyt(j)*icemsk(i,j)
     &              + psum(n)
```

### `gosbc.f`

Using .f instead of .F since .F has a lot of optional/not included code

```f90
      real icemsk(imt,jmt)
!     interactive land ice mask = 1 (no ice) = 0 (ice)
!     only in southern hemisphere to exclude precip over
!     Antarctica
      icemsk(:,:) = 1.0
      do j=2,int(jmt/2)
        do i=2,imtm1
          icemsk(i,j) = (1.-aicel(i,j,2))
        enddo
      enddo
...
          if (tmsk(i,j) .ge. 0.5) then
            sbc(i,j,ihflx) = sbc(i,j,ihflx) + fh*flux(i,j,isat)
     &                      *icemsk(i,j)
!           add virtual fluxes of salinity
            sbc(i,j,isflx) = sbc(i,j,isflx) + fs*flux(i,j,ishum)
     &                      *icemsk(i,j)
```

### `setembm.f`

```f90
!-----------------------------------------------------------------------
!     set land ice data and tracer grid ocean mask
!-----------------------------------------------------------------------

      call icedata
      dsealev = sealev

      if (.not. init) then
        fname = new_file_name ("restart_embm.nc")
        inquire (file=trim(fname), exist=exists)
        if (exists) call embm_rest_in (fname, is, ie, js, je)
      endif

```
