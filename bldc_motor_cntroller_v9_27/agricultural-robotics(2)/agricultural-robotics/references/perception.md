# Perception for crops, rows and weeds

## Choose the cheapest method that works

- **Green on brown** (vegetation on bare soil): excess-green or similar colour indices with thresholding. Cheap, fast, runs on a small board. OpenWeedLocator uses this approach.
- **Green on green** (weeds in crop): needs a learned model. Cost, latency and data requirements all rise.
- **Row detection:** classical pipelines (colour segmentation, scan lines, RANSAC or Hough line fitting) are fast and explainable. They struggle at early growth, with gaps, and with heavy weed cover. Add debouncing and a confidence output.

## Camera and lighting

- Use a global shutter or short exposure on moving platforms. Rolling shutter skews rows.
- Sun angle, shadows, dust, dew, and mud on the lens are daily conditions. Add a hood, a way to clean or inspect the lens, and exposure control tuned for field light.
- Mount height and pitch set your row-lookahead and ground resolution. Calibrate the camera-to-ground transform on the real machine.
- NIR or multispectral helps vegetation separation. It adds cost and calibration work.

## Latency and ground speed

Distance travelled during processing is speed times total latency. At 1 m/s and 150 ms total (capture, inference, actuation) that is 15 cm.

- Spot spraying or hoeing needs the camera-to-tool offset and an actuation delay, applied using odometry rather than wall-clock time.
- Measure end-to-end latency on the real robot. Do not estimate it.

## Models and edge deployment

- YOLO-family detectors are the usual choice for plants and weeds. Segmentation models give plant boundaries but cost more.
- Quantise and benchmark on the target board (Jetson, NPU). Check pre- and post-processing, not just inference time.
- Keep a classical fallback for row following when the model's confidence drops.

## Data

- Domain shift is the main risk: field, season, growth stage, lighting, soil colour, camera. Collect across all of them.
- Split train and test **by field and by date**, not by random frame. Random splits report accuracy that will not survive the next field.
- Label crop and weed separately and track metrics per class.
- Public datasets exist (for example PhenoBench, CWFID, the Bonn sugar beet sets, Weed-AI). Check licence, crop, camera and growth stage match before relying on them.

## Metrics that matter

- Crop recall and crop false-positive rate matter more than weed recall when the tool destroys what it hits. A missed weed costs a pass. A hit on a crop costs yield.
- Report per-growth-stage results. An average over the season hides the stage where it fails.
- For row following, report cross-track error against ground truth, not detector confidence.

## People and animals

- Camera or thermal detection of people and livestock is a useful extra layer. It is not validated as a safety function unless you have done that work. See `safety-and-testing.md`.
- False positives that stop the robot are an acceptable trade for many deployments. State that choice rather than tuning it away silently.
