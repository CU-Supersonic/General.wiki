The current version is v1.17.0 and was synced with the upstream on 8/25/2026.

# Land-Detector 

text

## Airspeed Sensor Re-Validation

text

Location:
`PX4-Autopilot/src/modules/airspeed_selector/airspeed_selector_params.yaml`

Parameters: 
- `ASPD_FS_T_START` (Default: -1.0 s)

Within this code, the parameter `ASPD_FS_T_START` is set to -1.0s by default, meaning the airspeed sensor will never be revalidated for the remainder of the flight (i.e. once it goes down once, it is down for the whole flight). This value has been changed to 1.0s so that the delay between deactivation and reactivation is half the time it takes to evaluate the land detector. We don't anticipate the airspeed sensor being deactivated for any reason other than a random spike, so there is no reason to have it deactivated for the remainder of flight.

## Landing Detector

text

### Land Detector Parameters

Location: 
`PX4-Autopilot/src//modules/land_detector/land_detector_params_fw.yaml`

Parameters:
- `LNDFW_VEL_XY_MAX` (Default: 5.0 m/s)
- `LNDFW_VEL_Z_MAX` (Default: 1.0 m/s)
- `LNDFW_XYACC_MAX` (Default: 8.0 m/s^2)
- `LNDFW_AIRSPD_MAX` (Default: 6.0 m/s)
- `LNDFW_TRIG_TIME` (Default: 2.0 s)

### Commander Parameters

Location:
`PX4-Autopilot/src/modules/commander/commander_params.yaml`

Parameters:
- `COM_DISARM_LAND` (Default: 2.0s)