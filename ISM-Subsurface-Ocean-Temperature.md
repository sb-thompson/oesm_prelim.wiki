## `iceocean.F`

```f90
2929 !:::::::::::::::::::::
2930 #if defined (LOVECLIP)
2931 !:::::::::::::::::::::
2932 
2933       subroutine loveclim_ocean_read (tempocn, maskwater, h, hw, vnull,
2934      *                                ifforce, ifctl, timeice)
...
2983           call readloveclim (tempo, 'tocean', 1)
...
3052           call ocn_int (tempo, along,alatg,nlong,nlatg, vnull, tempicur,
3053      *                  maskwaterdum, ifforce)
...
3090 !        Propagate into ice-grid ocean areas with null values 
3091 !        (under shelves, or not ocean in Loveclim).
3092 !        Do every call in case maskwater changes (could avoid by
3093 !        propagating everywhere first call).
3094 
3095       if (ifctl.eq.0) then
3096         call scopy (nx*ny, tempicur, 1, tempocn, 1)
...
3122       call love_ocn_ext (tempocn, maskwater, h, hw, vnull)      ! 777777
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