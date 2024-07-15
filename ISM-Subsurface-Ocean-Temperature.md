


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