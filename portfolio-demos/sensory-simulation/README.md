# AI Sensory Simulation

An interactive concept demo for matching simulated sensor readings to reference scent and flavour profiles.

## Run

Open [index.html](index.html) in a browser. Select a reference preset, adjust the four sliders, and observe the nearest profile and distance ranking.

## Method and limitations

The demo uses synthetic 0–100 feature values and root mean squared distance to compare each reading with fixed reference profiles. It is a simple nearest-profile classifier. It does not measure, generate or validate real scents or flavours, and it does not connect to hardware. All computation stays in the browser.
