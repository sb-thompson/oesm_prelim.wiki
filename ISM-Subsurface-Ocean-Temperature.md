## `iceocean.F`

```f90
2929 
!:::::::::::::::::::::
#if defined (LOVECLIP)
!:::::::::::::::::::::

      subroutine loveclim_ocean_read (tempocn, maskwater, h, hw, vnull,
     *                                ifforce, ifctl, timeice)
...
          call readloveclim (tempo, 'tocean', 1)
...
          call ocn_int (tempo, along,alatg,nlong,nlatg, vnull, tempicur,
     *                  maskwaterdum, ifforce)
...
!        Propagate into ice-grid ocean areas with null values 
!        (under shelves, or not ocean in Loveclim).
!        Do every call in case maskwater changes (could avoid by
!        propagating everywhere first call).

      if (ifctl.eq.0) then
        call scopy (nx*ny, tempicur, 1, tempocn, 1)
...
      call love_ocn_ext (tempocn, maskwater, h, hw, vnull)      ! 777777
3122
```

```f90
3507
      subroutine ocn_int (tempo, alono, alato, nlono, nlato, vnull, 
     *                    tempi, maskwater, ifforce)

!        Interpolate Liu/Levitus/Loveclim/Rcp/Csm ogcm temps (tempo) 
!        to ice grid (tempi) where ocean (maskwater=1) and non-null.
!        ifforce = 1 to force calculation of indices (setinterp),
!        needed only for liucorr/rcpcorr/loveanom/csmanom bias 
!        correction, or time of crossing from past (liu) to future 
!        (rcp). Otherwise setinterp is called first time only.
...
!        Interpolate non-null temps (tempo) to ice model grid (tempi)
(SBT: A lot of math under this)
```

```f90
3697
      subroutine love_ocn_ext (tempi, maskwater, h, hw, vnull)

!      More complex version of ocn_ext, for LOVECLIP.

!      Extends tempi (Loveclim temps, on ice grid) 
!      into null ocean areas (vnull, mostly under shelves), by 
!      iteratively propagating contiguous neighbors.
...
!        Set decay rates

      do j=1,ny
        do i=1,nx
          rdecay(i,j) = 0.
!--------------------------------------
          if (maskwater(i,j).eq.1) then
...
!        Propagate "good" tempi pts to null ocean pts. 
!        Do by 8pt-neighbor averaging, and iterating till no change.
...

```

## Figures

### Subsurface ocean temperatures - Ice model 

Ocean temperature at 400 m, what is saved by ice model from fort.92

<img src="https://github.com/user-attachments/assets/bed391fb-e2bc-4240-a8cd-0ffa31b0bdbb" width="500">

### Subsurface ocean temperature - separate UVic & ISM Interpolated sections

<img src="https://github.com/user-attachments/assets/9621f30c-03a4-4efc-b866-69297efc5e89" width="1000">

### Subsurface ocean temperature - deliniated UVic & ISM Interpolated sections

<img src="https://github.com/user-attachments/assets/79be32bb-4f70-4f0d-93a6-42b44323e993" width="500">


## Notes

* UVic and ISM have different masks for AIS - saved as null values
* UVic mask for AIS includes ice shelves, ISM does not
* Thought - Interpolation with null blows up?
* Investigate - how does ISM interpolate UVic temperature to ISM grid?
* ISM propagates ocean temperature under ice shelves using "contiguous neighbor iteration"

## UVic - ISM Ocean Temp Pipeline

