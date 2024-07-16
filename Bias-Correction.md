## Overview

In the ISM (? I don't think OSUVic does anything with bias correction), the model temperatures passed from OSUVic to the ISM can be bias corrections, i.e. (? adjusted from the calculated values based on differences between existing modeled values and observations). This (? does things).

There are three sections of the model which can be corrected - atmospheric temperature, ocean temperature, and precipitation. Here, we go over each individual correction, where it is found in the code, and any relevant background Schmitty see's fit to write down.

## Ocean temperature bias correction

Found in the `iceocean.F` file in `/pim/Code_em021623`, the ocean bias correction is as follows:

```f90
      do j=1,ny
        do i=1,nx
          if (work(i,j).ne.vnulla .and. work2(i,j).ne.vnullb)
   *        dtcor(i,j) = work(i,j) - work2(i,j)
        enddo
      enddo
...
c     apply bias correction (anomaly method):
      do j=1,ny
        do i=1,nx
          if (tempocn(i,j).ne.vnull .and. dtcor(i,j).ne.vnull) then
            tempocn(i,j) = tempocn(i,j) + dtcor(i,j)
          endif
        enddo
      enddo
```

The oceanic and atmospheric bias corrections generally function as $T_{Mod} - (T_{ModCTL} - T_{Obs})$

Here, $(T_{ModCTL} - T_{Obs})$ is calculated in the upper section of the code block, with `work` read from the levitus dataset and `work2` read using the `loveclim_ocean_read` subroutine. This creates the `dtcor` variable, which is added to the ocean temperature to complete the bias correction.

To remove the bias correction, comment out the line `tempocn(i,j) = tempocn(i,j) + dtcor(i,j)`.

## Atmospheric temperature bias correction

The atmospheric bias correction is applied in `iceclimgcm.F` in `/pim/Code_em021623`, as follows:

```f90
c        Apply anomaly to air temp (additive) and precip (multiplic.)

      do j=1,ny
        do i=1,nx
          zdt = rlapse*(togobs(i,j)-togctl(i,j))
          do im=1,nmon
            tmon(im,i,j) = tmon(im,i,j)
     *                   + tmonobs(im,i,j)-tmonctl(im,i,j)
     *                   + zdt
          enddo
        enddo
      enddo
```

The atmospheric bias correction follows the same underlying structure as the oceanic temperature bias correction: $T_{Mod} - (T_{ModCTL} - T_{Obs})$, with the `tmonobs` variable read from the racmo dataset and `tmonctl` (? read from somewhere). (? zdt has something to do with the lapse rate.

To remove the bias correction, comment out the lines `+ tmonobs(im,i,j)-tmonctl(im,i,j)` and `+ zdt`.

## Precipitation bias correction

The bias correction for precipitation is (? I'm pretty sure) applied in the `iceclimgcm.F` file in `/pim/Code_em021623`. The larger code section is as follows:

```f90
      do j=1,ny
        do i=1,nx
          do im=1,nmon
            zavc = pmonctl(im,i,j)
            zavo = pmonobs(im,i,j)
            zr = zavo / max (zavc, 1.e-6)
            zr = max (.03, min (30., zr)) 
            pmon(im,i,j) = pmon(im,i,j) * zr 
cAAA no bias correction
c            pmon(im,i,j) = zavo
            if (tlapseprecip.ne.0.) then 
              zdt = rlapse*(togobs(i,j)-togctl(i,j))
              pmon(im,i,j) = pmon(im,i,j) * (2.**(zdt/tlapseprecip))
            endif
          enddo
        enddo
      enddo

```
The line `pmon(im,i,j) = pmon(im,i,j) * zr`f90 (uncommented in the sample above) is the precipitation anomaly correction. 

The precipitation bias correction generally functions as: $P_{Mod}*P_{Obs}/P_{ModCTL}$

(? double check this ?) `pmon` stores precipitation while `zr` is the bias correction. 

To remove the precipitation bias correction, comment out `pmon(im,i,j) = pmon(im,i,j) * zr`

## On/Off

To actually use this anomaly method, you need to have certain flags turned on in the ice model code. In the `makeloveanom` file, there is a section for `DFLAGS` which allows you to turn on and off model functionalities. To use this anomaly method, the flags: `-DLOVECLIP -DLOVEANOM -DRACANTOBS -DATMOSDTRACMO=2.4` all need to be included. This allows the ice model to get (? anomaly/obs information from 'coupled' files (in our case, OSUVic)).


## Observations

You can also use observations in place of bias corrections in the model (? the model needs to read in the observations anyways). The goal with running the model with observations is to get a realistic ice sheet, allowing us to benchmark the model and maybe identify any outstanding issues (such as mass conservation).

To use observations in place model or bias-corrected model data, you'll need to make some small code edits. 

### Ocean Temperature

For the ocean temperatures, the code used in the bias corrections already reads in the observational ocean data (from the levitus dataset, found in `~/model_directory/pim/Data_levitus94`, saved as the variable `work`. In the code snippet from [above](#ocean-temperature-bias-correction), replace:

```f90
          if (tempocn(i,j).ne.vnull .and. dtcor(i,j).ne.vnull) then
            tempocn(i,j) = tempocn(i,j) + dtcor(i,j)
          endif
```
with

```f90
          if (work(i,j).ne.vnulla)
     &       tempocn(i,j) = work(i,j)
```

This sets the ocean temperature variable (`tempocn`) to the observed ocean temperature (`work`).

### Atmospheric Temperature

Replace:
```f90
            tmon(im,i,j) = tmon(im,i,j) 
     *                   + tmonobs(im,i,j)-tmonctl(im,i,j)
     *                   + zdt
```

with

```f90
            tmon(im,i,j) = tmonobs(im,i,j)
```

### Precipitation

Replace:
```f90
            pmon(im,i,j) = pmon(im,i,j) * zr
!AAA no bias correction
!            pmon(im,i,j) = zavo
            if (tlapseprecip.ne.0.) then 
              zdt = rlapse*(togobs(i,j)-togctl(i,j))
              pmon(im,i,j) = pmon(im,i,j) * (2.**(zdt/tlapseprecip))
            endif
```

with 

```f90
!            pmon(im,i,j) = pmon(im,i,j) * zr
cAAA no bias correction
!           SBT: only use observations
            pmon(im,i,j) = zavo
!            if (tlapseprecip.ne.0.) then 
!              zdt = rlapse*(togobs(i,j)-togctl(i,j))
!              pmon(im,i,j) = pmon(im,i,j) * (2.**(zdt/tlapseprecip))
!            endif

```