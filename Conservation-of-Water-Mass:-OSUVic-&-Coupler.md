## Mass moved through coupler

In the coupler file, some of the functions are primarily used to exchange water mass between the OSUVic and ISM models. The Coupler page goes into greater detail, but we list the water mass information exchanged below for reference.

### `climfile.nc` 

The climfile transcribes climate and water mass information from OSUVic into the ice sheet model using the `climfile`. The climfiles are written by the coupler and found in the `/pim/climfiles` directory. Each file is named `DATE.nc`, with DATE representing the model timestep in years. One climfile is written per 1-year model timestep. The information in this file starts out in the `tavg.DATE.01.01.nc` file, written yearly by OSUVic (? but deleted at the end of a ?timestep? unless the year is an OSKIP year). From `tavg`, the coupler reads in the following variables:

```
latitude, - OSUVic grid
longitude  
A_sat     - surface air temperature [°C]
F_precip  - precipitation []
F_evap    - evaporation []
O_temp    - ocean temperature [], at 302 and 457 m
```

The coupler takes a weighted average of the two `O_temp` levels to get the ocean temperature at 400 m, which is compatible with the depth intervals used in the ice model.

From here, the coupler writes these variables into the `climfile` as follows:

```
lat; lato = latitude
lon; lono = longitude
tair2m    = A_sat
tocean    = O_temp at 400 m
precip    = F_precip [] x 31536.0 []
evap      = F_evap [] x 31536.0 []
```

This concludes the water mass transfer from OSUVic to the ISM.

### `rivers.nc`

The `rivers.nc` file, written by the coupler, is used to transcribe the water mass (liquid and frozen) lost by the Antarctic ice sheet into OSUVic. While options exist in the `update_rivers` function to use static or no freshwater flux, we are only interested in the dynamic water flux option here (see coupler page for more details).

The water mass lost is read in from the ISM model through the `fort.92.nc` file, found in `/pim/ais`, which is updated every 1-year timestep with a wide range of ice model outputs. The variables used to get runoff are as follows:

```
runliqav  - total liquid runoff [m/yr] 
runfrozav - total frozen runoff [m/yr]
```

`runliqav` is a sum of (VARIABLES), while `runfrozav` consists entirely of calving. In order to use this information in OSUVic, the coupler performs a series of unit conversion calculations:

```
runliq [g/cm2/s * m2] = runliqav [m/yr] / 31556926.0 [s/yr] * 100 [cm/m] * area [m2] * 1 [g/cm3]
runfroz [cm/s * m2]   = runfrozav [m/yr] / 31556926.0 [s/yr] * 100 [cm/m] * area [m2]  
```

The runoff variables are then interpolated to the ice model grid and the `[m2]` unit removed when runoff is divided by the area of the ISM grid cell. The final runoff values written to the `rivers.nc` file are:

```
runliq [g/cm2/s] 
runfroz [cm/s]  
```

## `rivmodel.F`

This code deals with water discharge in OSUVic, and thus is what we pass the ISM runoff to in order to integrate it into the OSUVic. I won't list it here, but the `rivmodel.F` file reads in `rivers.nc` on lines 193-219, fairly straightforward, bringing in the variables:

```
runliq [g/cm2/s] 
runfrz [cm/s]  
```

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
```

The above code creates a mask for the antarctic ice sheet; on the lat/lon grid, it takes the `aicel` mask (1 where land ice, fraction where part land ice, and 0 where no land ice) and essentially flips it. Where we have 1 on `aicel`, the `1. - aicel` flips it, so that we have 0 where land ice. Multiplying this structure (`icemsk`) means that any variable will zero-out where there is land ice, and fraction down where there is a fraction of land ice. 

The following code processes runoff from other parts of OSUVic (mainly from land where the precipitation exceeded the water removed through soil moisture) and passes it to the appropriate river basins. 

![River Basin](https://github.com/sb-thompson/oesm_prelim/assets/171873780/a8bc2fdd-89a9-45b3-93d7-43b8b33bcfa4)


```f90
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
!          if (n .ne. 0 .and. n .ne. 61) then     !AIS runoff OFF
          if (n .ne. 0) then
!            psum(n) = sbc(i,j,iro)*dxt(i)*cst(j)*dyt(j) + psum(n)
            psum(n) = sbc(i,j,iro)*dxt(i)*cst(j)*dyt(j)*icemsk(i,j)
     &              + psum(n)
          endif
        enddo
      enddo
```

This sums the precipitation over each basin. The `nriv` variable contains the masks for each numbered river basin and `psum` is an array the length of the number of river basins. Essentially, this code block goes over each grid cell, takes the river basin number(`n = nriv(i,j)`), and if the river basin number isn't 0, adds the runoff from that grid-cell into the `psum(n)` array. Run over each OSUVic grid cell, you get the integrated discharge for each river basin.

What you're actually adding up is the surface boundary condition data for surface runoff (`sbc(i,j,iro)`), x/y size of a grid-cell (`dxt`, `dyt`), "cosine of "t" grid point latitude" (`cst`), multipled by the ice mask (`icemsk`), which zeros out precipitation over land ice (? just ais?). Adding the precip to `psum` (itself) works to sum up each grid cell. 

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

This calculates the total discharge for each discharge point (`ndis`) and hands it over to the rest of OSUVic. For each grid-cell, it looks to see if there is a discharge point at that point. If there is, it takes the `psum` variable from earlier, multiplies it by `wdar` ("discharge weights over discharge area", see `riv.h`), adds it to the local `disch` ("discharge from continents (g cm-2 s-1)") variable. 

It then updates the surface boundary conditions for salt flux by taking the current surface boundary conditions for salt flux (`isflx`) and subtracting the average ocean sea surface salinity (`socn`) multiplied by the total basin discharge (`psum`) x discharge weights (`wdar`).

Next, it adds the liquid runoff (`runliq`) from the `rivers.nc` file (produced by the ISM) into the discharge variable (`disch`). It also updates surface boundary condition for salt flux again using the same processes as above. This effectively passes the liquid runoff mass flux from the ISM to OSUVic.  

At the very end, it calls `setbcx` to update the surface boundary condition for salt flux.

??? Missing unit conversion in `disch(i,j) = disch(i,j) + runliq(i,j)`?? I don't see the x 10 in the code. Am I missing something? Update: no, it looks like discharge is in [g cm-2 s-1].

### `therm.f`

Now for the frozen runoff

```f90
!-----------------------------------------------------------------------
!           LDW: add IS frozen runoff as sea ice
!-----------------------------------------------------------------------
! ericnote: dh is added to hice, so in units m???
!               and runfrz is in units cm/s
              dh = dh + runfrz(i,j) * dts
! end ericmod

!             adjust ocean fluxes for ice growth or melt
              dhflxi = dh
```

```f90
!-----------------------------------------------------------------------
!           calculate new area and thickness from thermodynamics
!-----------------------------------------------------------------------
!           use minimum area (amin) of open water
            ai = max(amin, aice(i,j,index))
            aice3 = aice(i,j,index) + ((1.0 - ai)*max(c0, dho)/ho
     &         + 0.5*min(c0, dhi)*ai/(hice(i,j,index) + epsln))
!           update ice and snow thickness
            hice3 = hice(i,j,index) + dh
            hsno3 = hsno(i,j,index) + dhs
```


## `embm.f`

```f90
      do j=jsp1,jem1
        do i=isp1,iem1
          ...
          else
            sbc(i,j,iro) = sbc(i,j,iro) + dts*runoff(i,j)
          endif
        ...
        enddo
      enddo
```

This section of the code is what calculates the surface boundary condition for surface runoff (`sbc(i,j,iro`) on land (where `land_map(i,j) = 0`, i.e. in the `else` section of the code.) I'm removing the if/elseif section to streamline this section, but the removed code is found on lines 110 - 126 of `embm.f`. This section takes the `runoff` variable (calculated in `fluxes.f`), multiplies it by the timestep (`dts`), and saves it to the surface boundary condition. 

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
```

OSUVic gets land-based runoff from taking the water mass absorbed by soil moisture and, if there is any excess, adding that to liquid runoff from land. This section in the code calculates soil moisture and stores any excess water mass as runoff.  The code looks for grid-cells where `tmsk .lt. 0.5 .and. land_map .eq. 0` (the ocean mask is less than 0.5 and land exists, see below for how `land_map` is created). It calculates the soil moisture absorption from surface specific humidity (`ishum`, +), precipitation (`precip`, -), and precipitation as snow (`psno`, +). 

Next, it takes soil moisture (`soilm`), subtracts the specific humidity flux (`ishum`) times the timestep (`dts`), (? takes a max), (? sets another part of `soilm` equal to the original soil moisture). Then, the code checks if the soil moisture is greater than the field capacity of soil water (`soilmax`)

If the total moisture moving towards the soil is greater than the maximum soil moisture (`soilmax`), soil moisture is set to the maximum (`soilm(i,j,2) = soilmax`); if it's greater, it set's the soil moisture to the maximum and stores the remaining water in the runoff variable (`runoff`). If the soil moisture is less than the maximum, it stays at it's current value and runoff at that grid-cell is set to (? 0). 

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

This create the `land_map` used above. Functionally, it looks at the `aicel` and `tmsk` variables, and if there is less than 0.5 fraction of land ice `aicel` and less than 0.5 of ocean `tmsk`, then it sets the cell in `land_map = L` (a.k.a. 0), which indicates there is dry land there. In ice age/ modern runs where Antarctica is glaciated, the `land_map` might no include any dry land around the AIS, but if Antarctica deglaciates, it will properly indicate dry land there!

## Notes

So when OSUVic calculates runoff, it does take humidity (? evap for us?) into account, as the land runoff variable accounts for water mass loss due to humidity. Since the liquid runoff from the ice model also takes evaporation into account (it's used when calculating the mass balance), then the land and ice runoff both account for evaporation, and it may not be the source of our ice vs salinity problem.