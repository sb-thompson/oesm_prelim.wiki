## Overview

In the ISM (? I don't think OSUVic does anything with bias correction), the model temperatures passed from OSUVic to the ISM can be bias corrections, i.e. (? adjusted from the calculated values based on differences between existing modeled values and observations). This (? does things).

There are three sections of the model which can be corrected - atmospheric temperature, ocean temperature, and precipitation. Here, we go over each individual correction, where it is found in the code, and any relevant background Schmitty see's fit to write down.

## Ocean temperature bias correction

Found in the `iceocean.F` file in `/pim/Code_em021623`, the ocean bias correction is as follows:

```
c     apply bias correction (anomaly method):
      do j=1,ny
        do i=1,nx
          if (tempocn(i,j).ne.vnull .and. dtcor(i,j).ne.vnull) then
            tempocn(i,j) = tempocn(i,j) + dtcor(i,j)
          endif
        enddo
      enddo
```

## Atmospheric temperature bias correction

The atmospheric bias correction is applied in `iceclimgcm.F` in `/pim/Code_em021623`, as follows:

```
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
The line `pmon(im,i,j) = pmon(im,i,j) * zr` (uncommented in the sample above) is the precipitation anomaly correction. 

The precipitation bias correction generally functions as: P_{Mod}*PObs/PModCTL


(? double check this ?) `pmon` stores precipitation while `zr` is the bias correction. 



