# References

1. [Simulations Of Busy Probabilities In The ALPIDEChip And The Upgraded ALICE ITS Detector](https://cds.cern.ch/record/2312057/files/PoS(TWEPP-17)147.pdf)
1. [Overview of the ALPIDE Pixel Sensor Chipwith focus on Readout Features](https://indico.cern.ch/event/666016/contributions/2722251/attachments/1523408/2380925/20170914-ALPIDE-FoCal-Study-Aglieri.pdf)
1. [ALPIDE Chip Overview - ITS Upgrade Readout Electronics Production Readiness Review13 April 2018](https://www.phenix.bnl.gov/WWW/publish/mxliu/sPHENIX/ITS-Reviews/Electrical-PRR-04132018/WP10_PRR_ALPIDE_v0.pdf)
1. [Tracking Cosmic Muons with the ALICE Pixel DetectorA Study of Monolithic Active Pixel Sensors](https://www.physi.uni-heidelberg.de/Publications/M_Donner_BachelorThesis.pdf)
1. [ALPIDE Operations Manual - v0.3 25 July 2016](https://wiki.gsi.de/pub/Main/PixelDetectorGroup/ALPIDE-operations-manual-version-0_3.pdf)
1. [ALPIDE Visualiser - ALPIDE Arduino Shield](https://cds.cern.ch/record/2283978/files/Report_Fullv4.pdf)


# Simulation and reconstruction default configuration

## ROFrame length (default values)

`roFrameLengthInBC = DEFROFLengthBC = o2::constants::lhc::LHCMaxBunches / 9 = 396`

`o2::constants::lhc::LHCBunchSpacingNS = 24.950785`

Em ns: `DEFROFLengthBC = o2::constants::lhc::LHCMaxBunches / 9 * o2::constants::lhc::LHCBunchSpacingNS = 9880.5107`

* RO Frame Length $` = 9.88 \mu \text s = 9.8805107e-06 \text s `$

## Cluster masking
Clusters presentes em ROFrames sequenciais são mascarados (ignorados). O parâmetros de configuração da mascara são representados em números de cruzamentos de pactoes do LHC: `maxBCDiffToMaskBias` e 

* `Detectors/ITSMFT/common/reconstruction/include/ITSMFTReconstruction/ClustererParam.h`
* `Detectors/ITSMFT/common/base/include/ITSMFTBase/DPLAlpideParam.h`

`int maxBCDiffToMaskBias = 10; ///< mask if 2 ROFs differ by <= StrobeLength + Bias BCs, use value <0 to disable masking`


# Occupancy and pile-up statistics

Poisson distribution: $`P(k_{\text{ events in interval } t}) = \frac{(rt)^k e^{-rt}}{k!}`$ (Source: [Poisson distribution - Wikipedia](https://en.wikipedia.org/wiki/Poisson_distribution))

## Single pixel occupancy probability

Single pixel occupancy probability (per ROFrame of 9.8805107e-06 s) as a function of (single pixel) event rate is given by 

```math
P_{\text{occupancy}} = 1 - (P_0)
```

```
TF1 *occupancyProb = new TF1("OccupancyProb","1 - (TMath::PoissonI(0,x*9.8805107e-06))",0,100000);
occupancyProb->Draw()
```

```
TF1 *ROFrameOccupancyProb = new TF1("ROFrameOccupancyProb","1 - (TMath::PoissonI(0,x*9.8805107e-06))",0,10000);  ROFrameOccupancyProb->Draw()
```

![image](![image](file:///home/marcosderos/Desktop/uploads/46e9dcb4897cdc41b4b8255fe4a49f53/image.png)uploads/46e9dcb4897cdc41b4b8255fe4a49f53/image.png)


## Efficiency loss due to pile-up and masking 

Miss identification of a charged particle crossing the active region of a sensor can be attributed to 

1. Charge generation bellow the threshold of the ALPIDE sensor
2. Pile-up events, where a single cluster is observed due to the passage more then one particle
3. Cluster is ignored due to masking.
  
The probability of the combined effects 2 and 3 can be estimated by the probability of 2 or more events ocuring on the same pixel during the duration of two ROFrames (the second frame considers cluster masking). This is given by 
```math
P_{\text{pile-up/masking}} = 1 - (P_0 + P_1)
```
or

```math
P_{\text{pile-up/masking}}(t,r) = 1 - \left(\frac{(rt)^0 e^{-rt}}{0!} + \frac{(rt)^1 e^{-rt}}{1!}\right) =  1 - \left(e^{-rt}( 1 + (rt)\right)
```

Considering ALPIDE default configuration parameters, the extended duration can be regarded as $`t = 1.9761021e-05 s`$. Thus, the pile-up and masking loss probability is a function of the interaction rate $`r`$.

```
TF1 *pileup = new TF1("pileup","1 - (TMath::PoissonI(0,x*1.9761021e-05)+TMath::PoissonI(1,x*1.9761021e-05))",0,500000);
pileup->Draw()
```
![image](uploads/247f383716c5a89c85bf8da1e0d36260/image.png)

```
TF1 *pileup = new TF1 *pileup = new TF1("pileup2","1 - (TMath::PoissonI(0,x*1.9761021e-05)+TMath::PoissonI(1,x*1.9761021e-05))",0,10000);
pileup->Draw()

```
![image](uploads/dfeb1d2ce1a8b865c21da9073fe46407/image.png)


### Efficiency vs. Interaction rate

Let's define the detection efficiency as the ratio between the number of observed events (clusters) to the total number of events (particles):

```math
\epsilon = \frac{n_\text{Clusters}}{n_{particles}}
``` 

The average number of valid clusters observed per second is given by $` n_\text{Clusters} = P_{\text{occupancy}}/t_\text{ROF}`$, while the average number of protons is simply the interaction rate $`r`$. Thus

```math
\epsilon = \frac{P_{\text{occupancy}}}{2rt_\text{ROF}}
``` 
where a factor 2 is applied to $`t_\text{ROF}`$ to account for the cluster masking

```
TF1 *efficency = new TF1("efficency","(1 - (TMath::PoissonI(0,2*x*9.8805107e-06)))/x/9.8805107e-06/2",0,500000); efficency->Draw()
```