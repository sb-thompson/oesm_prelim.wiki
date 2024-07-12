Ocean temperature - UVic to ISM interpolation

Same interpolation method (`ocn_int`) used on model and observed (woaa) temperatures.

### `iceocean.F`

```f90
      subroutine loveclim_ocean_read (tempocn, maskwater, h, hw, vnull,
     *                                ifforce, ifctl, timeice)

!     Reads current Loveclim climate file for ocean temperatures.
!     Bilinearly interpolates to ice grid (first call(s) only, saved in 
!     tempicur or tempictl, depending on ifctl), and propagates 
!     under shelves and to any null regions using contiguous neighbor 
!     iteration (every call). Returns in tempocn(nx,ny).
...
        if (ifctl.eq.0) then
! ericmod 20230214, change to tocean_woa for readloveclim call
          call readloveclim (tempo, 'tocean', 1)
...
        if (ifctl.eq.0) then
          call ocn_int (tempo, along,alatg,nlong,nlatg, vnull, tempicur,
     *                  maskwaterdum, ifforce)
...
!        Propagate into ice-grid ocean areas with null values 
!        (under shelves, or not ocean in Loveclim).
!        Do every call in case maskwater changes (could avoid by
!        propagating everywhere first call).

      if (ifctl.eq.0) then
        call scopy (nx*ny, tempicur, 1, tempocn, 1)
      else
```

```f90
      subroutine ocn_int (tempo, alono, alato, nlono, nlato, vnull,
     *                    tempi, maskwater, ifforce)

!        Interpolate Liu/Levitus/Loveclim/Rcp/Csm ogcm temps (tempo) 
!        to ice grid (tempi) where ocean (maskwater=1) and non-null.
!        ifforce = 1 to force calculation of indices (setinterp),
!        needed only for liucorr/rcpcorr/loveanom/csmanom bias 
!        correction, or time of crossing from past (liu) to future 
!        (rcp). Otherwise setinterp is called first time only.

```

### `iceutil.F`

```f90
      subroutine scopy (n, a, inca, b, incb)
c     Duplicates Cray scopy 
      dimension a(*), b(*)
      ib = 1
      do ia=1,n,inca
        b(ib) = a(ia)
        ib = ib + incb
      enddo
      return
      end
```