First sketches: meeting at MODE workshop (09/06/25) - Jeff, Tommaso, Pietro


Tau decays (in the atmosphere):

$\tau -> e\nu$: surrogate S_e -> gives Ne (E>Ethresh, x, eta, t),  Nmu(E>Ethresh, \Delta x, \Delta y, \Delta t)
$\tau -> had$: surrogate S_n -> gives Ne (E>Ethresh, x, eta, t),  Nmu(E>Ethresh, \Delta x, \Delta y, \Delta t)
`

Forward pipeline:

CORSIKA (power law spectrum) -> reweight -> tau decay -> Surrogate (S_e or S_n) -> Output of the surrogate model is the energy of the particle.

Surrogate takes Etau, thetatau as input, gives Smu Se as output -> information matrix I(...)


Need a trigger condition (N>thresh). In SWGO, differentiable surrogate of a simple triggering function (approximating a Poisson distribution...)

Surrogate gives the map to a flat surface, and then we have a mapping to the irregular surface.

Retrain model for air density, magnetic field of the Earth, etc.

Tilt $\theta_{relative}$ to be considered as parameter, whereas the angle of the tau is not (1km over a valley, density of air constant, etc): $S_\mu(.E>E_{thresh}, \theta_{relative}, \Delta x, \Delta y, \Delta t )$

Each point gives you Delta t, find magnitude at each point, minimize to get plane of minimum time deviation. We project onto it, and that should minimize the effect off this approximate treatment.

Tasks:

- $S_\mu, $S_e$ (paper)
- $I(...)$ and $\mathcal{L}(\hat{E_\tau}, \hat{\theta_\tau}, \hat{y} | x_d, y_d)$ (paper)

Threshold in energy: technical proposal has deposited energy as a function of energy: can convert that into number of photons.

DAQ output stil uncertain.


$\Phi_\mu (\Delta R, \Delta t, \theta_{tilt}, E)$, where R is the radius of the ellipse (projection on the tilted plane of the circle of radius $\Delta R$ of the tau.
$\Phi_e(\Delta R, \Delta t, E)$
This must be validated with "Corsika to the end" vs "Corsika to plane, then projection"
Need to convert it to $Charge_i, t^{first}_i$ for each detector with position ${x_i, y_i}$, using the detector knowledge. This must be differentiable or we need a surrogate.


Could add penalty terms on the steepness of the mountain (using perpendicular vector to the triangles)


Likelihood function for $i$th detector element: 
$\mathcal{L}( charge_i, t^{first}_i | E_\tau, \theta_\tau, \phi_\tau, X_{0,\tau}, Y_{0,\tau}) = \Pi_i Poisson(charge_i, t^{first}_i | E_\tau, \theta_\tau, \phi_\tau, X_{0,\tau}, Y_{0,\tau})$


$Flux_\tau$ -> Surrogates $S_e, S_\mu$ --> $Readout(x_i, y_i)$ -> $ch_i, t_i$ -> $\partial^2 L)$ -> $U(\partialU/\partial\theta)$ -> back to Readout

Flux is straigthforward. difficulty 2/10
Surrogate, diff 7/10
Readout 3/10
Likelihood 7/10
Utility 10/10

