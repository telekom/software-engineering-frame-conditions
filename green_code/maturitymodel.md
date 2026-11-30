# Green code

|                            | 1. Big Challenges | 2. Baseline | 3. Intermediate | 4. Advanced | 5. Expert |
|----------------------------| -------------- | -------- | ------------ | -------- | ------ |
| Power Measurment | Nothing | only CPU usage | Parts of the application are measured |For all components of the system | For Software and Hardware (without Data Center) |
| Automatic scalability | No scalability | Only partly upscalable | Partly scalable |  | All components independently scalable |
| Deployment Platform  | Not scalable | Manually scalable | | | Automatically scalable |
| Code | Not optimized |  | |  | _hot paths_ fully optimized|
| Logging / metrics | too much | filter out unnecessary data | |  | only necessary data stored, seamless increase on demand (debugging) |