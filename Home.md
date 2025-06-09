First sketches: meeting at MODE workshop (09/06/25) - Jeff, Tommaso, Pietro


Tau decays (in the atmosphere):

$\tau -> e\nu$: surrogate S_e -> gives Ne (E>Ethresh, x, eta, t),  Nmu(E>Ethresh, x, eta, t)
$\tau -> had$: surrogate S_n -> gives Ne (E>Ethresh, x, eta, t),  Nmu(E>Ethresh, x, eta, t)
`

Forward pipeline:

CORSIKA (power law spectrum) -> reweight -> tau decay -> Surrogate (S_e or S_n) -> N_e/mu


Surrogate takes Etau, thetatau as input, gives Smu Se as output -> information matrix I(...)


Need a trigger condition (N>thresh). In SWGO, differentiable surrogate of a simple triggering function (approximating a Poisson distribution...)


Tasks:

- $S_\mu, $S_e$ (paper)
- $I(...)$ and $\mathcal{L}(\hat{E_\tau}, \hat{\theta_\tau}, \hat{y} | x_d, y_d)$ (paper)




