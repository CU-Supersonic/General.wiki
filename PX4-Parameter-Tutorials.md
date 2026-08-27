The current version is v1.17.0 and was synced with the upstream on 8/25/2026.

# Land Detection

PX4 continuously evaluates whether the aircraft is "landed" from flight dynamics data, and if that flag holds for long enough, a separate timer auto-disarms the aircraft which zeroes the control surface output as well as the motor. In order for this to happen, **four** raw conditions must be true simultaneously for the length of time defined by `LNDFW_TRIG_TIME`, but leaving it (declaring airborne again) can happen immediately once the raw condition clears. This is why a brief speed recovery can un-trigger a land declaration in well under a second, even though triggering it took the full window.

```cpp
landDetected = _airspeed_filtered < LNDFW_AIRSPD_MAX
            && _velocity_xy_filtered < vel_xy_max_threshold   // see 0.7x note below
            && _velocity_z_filtered < LNDFW_VEL_Z_MAX
            && _xy_accel_filtered < LNDFW_XYACC_MAX
            && _velocity_rot_filtered < max_rotation_threshold; // usually INFINITY, see below
```

Not all four inputs are the same kind of measurement, which matters for understanding failure modes.
 
| Signal | Topic | Derivation |
|---|---|---|
| XY velocity | `vehicle_local_position.vx/vy` | **EKF2 fused estimate:** GPS Doppler velocity + IMU accel integration between updates. Inherently redundant. |
| Z velocity | `vehicle_local_position.vz` | **EKF2 fused estimate:** baro altitude rate + GPS vertical velocity + IMU integration. |
| Airspeed | `airspeed_validated.true_airspeed_m_s` | **Single physical sensor** (pitot-static differential pressure), only *checked against* the EKF estimate, not fused into it. No redundancy unless a second physical sensor is configured (`ASPD_PRIMARY`, `ASPD_SCALE_1/2/3`). |
| XY acceleration | `vehicle_acceleration`, rotated via `vehicle_attitude` | Calibrated raw accelerometer, body-to-earth frame rotation. Not deeply fused. |
| Rotation rate (fallback only) | `vehicle_angular_velocity` | Calibrated raw gyroscope. |
 
## Airspeed Parameters

Airspeed is the single point of failure among these, as well as the culprit for our loss of signal on TF-001. When the airspeed value is invalid:

```cpp
if (!airspeed_from_sensor || !PX4_ISFINITE(airspeed_validated.true_airspeed_m_s)
    || hrt_elapsed_time(&airspeed_validated.timestamp) > 1_s) 
    {
        _airspeed_filtered = 0.0f;
        airspeed_invalid = true;
    }
```

Airspeed counts as invalid if it is not from a real sensor, is not finite, or is just stale by >1s. When invalid:

- `_airspeed_filtered` is forced to `0.0f` which makes the airspeed condition becomes a trivial pass, not a real check.
- The XY-velocity threshold tightens: `vel_xy_max_threshold = airspeed_invalid ? 0.7 * LNDFW_VEL_XY_MAX : LNDFW_VEL_XY_MAX`.
- `LNDFW_ROT_MAX` only activates as a fallback when both airspeed *and* GPS/EKF groundspeed (`v_xy_valid`) are invalid at once, but with a working GPS this stays bypassed (`INFINITY`) regardless of airspeed state.

### Airspeed Validator
 
`AirspeedValidator.cpp` runs four independent checks; **any one failing** marks airspeed invalid; **all four** must pass to be considered good:
 
- **Data-stuck check** — sensor reporting an unchanging value for too long.
- **Innovation check** — EKF's synthetic (groundspeed-minus-wind) airspeed vs. the sensor
  reading; gated by `ASPD_FS_INNOV` (threshold) and `ASPD_FS_INTEG` (time-integrated
  exceedance).
- **Load factor check** — consistency between reported airspeed and required lift given
  current load factor.
- **First-principle check** — sanity check using pitch/throttle/airspeed-derivative
  relationships.

Recovery logic (`update_airspeed_valid_status()`):

```cpp
} else if (_checks_clear_delay > 0.f && (timestamp - _time_checks_failed) > _checks_clear_delay * 1_s) {
    _airspeed_valid = true;   // only reachable if _checks_clear_delay is positive
}
```

`_checks_clear_delay` is bound to **`ASPD_FS_T_START`**, documented as *"delay before switching back to using airspeed sensor if checks indicate sensor is good. Set to a negative value to disable the re-enabling in flight."* **Default is `-1.0` — re-validation is disabled by default.** Once invalid, a sensor stays invalid for the rest of the flight regardless of how sane its readings become afterward, unless this is set positive.

| Parameter | File | Meaning | Default |
|---|---|---|---|
| `ASPD_FS_T_START` | `airspeed_selector_params.yaml` | Delay before re-trusting a recovered airspeed sensor in flight. Negative = never | -1.0 s |
| `ASPD_FS_T_STOP` | `airspeed_selector_params.yaml` | Delay before marking a failing sensor invalid | 1.0 s |
| `ASPD_FS_INNOV` | `airspeed_selector_params.yaml` | Innovation threshold that starts the fail-integrator | (unchanged) |
| `ASPD_FS_INTEG` | `airspeed_selector_params.yaml` | Time-integrated innovation exceedance required to trip the innovation check | (unchanged) |

## Commander Parameters

text

| Parameter | File | Meaning | Default |
|---|---|---|---|
| `COM_DISARM_LAND` | `commander_params.yaml` | Delay from "landed" declared → actual disarm. ≤0 disables auto-disarm-on-land entirely | 2.0 s |

## Land Detector Parameters

text

| Parameter | File | Meaning | Default |
|---|---|---|---|
| `LNDFW_VEL_XY_MAX` | `land_detector_params_fw.yaml` | Max horizontal velocity considered "landed" | 5.0 m/s |
| `LNDFW_VEL_Z_MAX` | `land_detector_params_fw.yaml` | Max vertical velocity considered "landed" | 1.0 m/s |
| `LNDFW_XYACC_MAX` | `land_detector_params_fw.yaml` | Max horizontal earth-frame accel considered "landed" | 8.0 m/s² |
| `LNDFW_AIRSPD_MAX` | `land_detector_params_fw.yaml` | Max airspeed considered "landed" | 6.0 m/s |
| `LNDFW_TRIG_TIME` | `land_detector_params_fw.yaml` | Continuous-hold time before declaring landed. **`reboot_required: true`** | 2.0 s |
| `LNDFW_ROT_MAX` | `land_detector_params_fw.yaml` | Fallback rotation-rate threshold; only active if airspeed *and* GPS velocity both invalid | 0.5 deg/s |