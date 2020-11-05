Template banks are used to match filter signal waveforms for the detection of GWs. Template bank generating algorithms have the purpose of generating the minimum number of waveforms such that any waveform in that parameter space can be recovered with a fitting factor of 0.97 or higher. \
Define \
\begin{equation}
    O(h_1, h_2) = \frac{(h_1, h_2)}{\sqrt{(h_1,h_1) (h_2, h_2)}}
\end{equation}\
as the normalized overlap between two waveforms - tells us how much the waveforms match. So, look at two points in param space that are close to each other, if $\lambda$ set of params (intrinsic), then point close to this point has params - $\lambda + \Delta\lambda$. Then overlap for waveforms at these two points for $\Delta\lambda \approx $ 0 is,\
\begin{equation}
    O(h(\lambda), h(\lambda + \Delta\lambda)) \approx 1 + \frac{1}{2} \left (\frac{\partial^2O}{\partial\Delta\lambda^i \; \partial\Delta\lambda^j} \right) \delta\lambda^i \delta\lambda^j
\end{equation}\
The 1 basically says at $\Delta\lambda = 0$ overlap is 1. Second term gives us deviation from this at leading order, define this as $-g_{ij}\delta\lambda^i \delta\lambda^j$.\
$\tau_0$, $\tau_3$ coordinates are used. The PN expansion of phase evolution for non-spinning binary can be written as a linear combination of $\tau_0$ and $\tau_3$.
