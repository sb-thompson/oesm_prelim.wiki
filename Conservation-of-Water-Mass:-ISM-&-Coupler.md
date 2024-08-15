### `iceshow.F`

```f90
subroutine icetabbud(...)

...

          zacc =   (   budgsnow(i,j)
     *               + budgrain(i,j)
     *             ) * zfedge
          zabl =   (                 budgevap(i,j)
     *                             + baseperc(i,j) - basefrml(i,j)
     *               + oceanmelt(i,j)
     *             ) * zfedge
     *             + facemelt(i,j) + cliffmelt(i,j) + calvice(i,j)
     *             - budgneg(i,j)

          totacc  = totacc  + zacc*darea(i,j)*dt
          totabl  = totabl  + zabl*darea(i,j)*dt

            runliqav(i,j)    = runliqav(i,j)
     *                       + zbasp*dt
     *                       - zbfrm*dt
     *                       + zocme*dt
     *                       + zface*dt
            runfrozav(i,j)   = runfrozav(i,j)
     *                       + zcalv*dt
     *                       + zclif*dt
```

This subroutine calculates the individual melt components and sums them to get the total ablation and accumulation. It also sums the individual melt/mass loss components to get the `runliqav` and `runfrozav` variables passed from the ISM to OSUVic through the `rivers.nc` file. 

`runliqav` is a combination of basal melt (? `baseperc`/`zbasp`), refreezing at the base (`basefrml`/`zbfrm`), ocean melt (`oceanmelt`/`zocme`), and face melt (`facemelt`/`zface`). `runfrozav` combines calving (`calvice`/`zcalv`) and cliff failure (`cliffmelt`/`zcliff`). The total ablation sums all these terms, in addition to surface evaporation (`budgevap`). 

```f90
c           apply corrections for budgneg: 
            zsnow = budgsnow(i,j) *zfedge + zdsn
            zrain = budgrain(i,j) *zfedge
            zevap = budgevap(i,j) *zfedge * zfac
            zbasp = baseperc(i,j) *zfedge * zfac
            zbfrm = basefrml(i,j) *zfedge * zfac
            zocme = oceanmelt(i,j)*zfedge * zfac
            zcalv = calvice(i,j)          * zfac
            zface = facemelt(i,j)         * zfac
            zclif = cliffmelt(i,j)        * zfac

            totrain = totrain + zrain*darea(i,j)*dt
            totbasp = totbasp - zbasp*darea(i,j)*dt
            totbasf = totbasf + zbfrm*darea(i,j)*dt
            totocme = totocme - zocme*darea(i,j)*dt
            totcalv = totcalv - zcalv*darea(i,j)*dt
            totface = totface - zface*darea(i,j)*dt
            totclif = totclif - zclif*darea(i,j)*dt

            zacc2 = zsnow + zrain
            zabl2 = zevap + zbasp - zbfrm + zocme
     *                    + zface + zclif + zcalv

            totacc2  = totacc2 + zacc2*darea(i,j)*dt
            totabl2  = totabl2 + zabl2*darea(i,j)*dt

            totare2  = totare2 + zfedge*darea(i,j)

            oceanmeltav(i,j) = oceanmeltav(i,j) + zocme*dt
            facemeltav(i,j)  = facemeltav(i,j)  + zface*dt
            cliffmeltav(i,j) = cliffmeltav(i,j) + zclif*dt
            calviceav(i,j)   = calviceav(i,j)   + zcalv*dt
```

```f90
c         as in setting of budgall in icectl, i.e.:
          if (maskwaterprev(i,j).eq.0 .and. bedge(i,j).gt.0.) then
            zfedge = 1.
          else
            zfedge = fedge(i,j)
          endif
c         budgall(i,j) = 
c    *           (   budgsnow(i,j) - budgevap(i,j) 
c    *             + budgrain(i,j) - baseperc(i,j) + basefrml(i,j)
c    *             - oceanmelt(i,j)
c    *           ) * zfedge
c    *           - facemelt(i,j) - cliffmelt(i,j) - calvice(i,j)

          zacc =   (   budgsnow(i,j)
     *               + budgrain(i,j)
     *             ) * zfedge
          zabl =   (                 budgevap(i,j)
     *                             + baseperc(i,j) - basefrml(i,j)
     *               + oceanmelt(i,j)
     *             ) * zfedge
     *             + facemelt(i,j) + cliffmelt(i,j) + calvice(i,j)
     *             - budgneg(i,j)

          totacc  = totacc  + zacc*darea(i,j)*dt
          totabl  = totabl  + zabl*darea(i,j)*dt

```

### `iceutil.F`

```f90
      dt  = 86400.
```

### `icectl.F`

```f90
        do j=1,ny
          do i=1,nx
c           if sfc atmos budget is +ve over land, set fraction to 1:
c           (also see comments in iceocean for shelf, fedge = 1)
            if (maskwater(i,j).eq.0 .and. bedge(i,j).gt.0.) then
              zfedge = 1.
            else
              zfedge = fedge(i,j)
            endif
            budgall(i,j) =
     *                 (   budgsnow(i,j) - budgevap(i,j)
     *                   + budgrain(i,j) - baseperc(i,j) + basefrml(i,j)
     *                   - oceanmelt(i,j)
     *                 ) * zfedge
     *                 - facemelt(i,j)
          enddo
        enddo

```