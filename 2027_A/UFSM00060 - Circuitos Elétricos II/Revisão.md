# Resumo de Consulta

## Conversão RMS

$v(t)=V_p\cdot \sin(\omega t+ \theta)=V_p\cdot \cos (\omega t-90°) = V_p\angle \theta$  
$V_p(t)=\sqrt 2 \cdot V_{RMS}(t)$  
$\omega = 2\pi f$

## Potência

- Potência Complexa

$$S=P+jQ = V\cdot I^*$$

- Potência Apartente $[VA]$

$$|S|=V_{RMS}\cdot I_{RMS}$$
$$ |S|=\sqrt{P^2+Q^2}$$

- Potência Ativa (média, real)

$$ P= S\cdot \cos(\theta) =S\cdot FP \space [W]$$

- Potência Reativa

$$ Q=\sqrt{S^2-P^2} \space[VAr]$$

- Fator de Potência

$$ FP=\frac{P}{S}=\cos (\phi)$$

- Potência

$$ P=\frac {V_p \cdot I_p}{2}\cdot \cos{(\theta_V-\theta_i)} \space[W]$$
$$ Q=\frac {V_p \cdot I_p}{2}\cdot \sin{(\theta_V-\theta_i)} \space[VAr]$$


- **Potência Complexa** $[\text{VA}]$

  $\displaystyle S = P + jQ = \mathbf{V}_{\text{rms}} \cdot \mathbf{I}_{\text{rms}}^* = \frac{1}{2}\mathbf{V}_p \cdot \mathbf{I}_p^*$

- **Potência Aparente** $[\text{VA}]$

  $\displaystyle |S| = V_{\text{rms}} \cdot I_{\text{rms}} = \frac{V_p \cdot I_p}{2}$  
  $\displaystyle |S| = \sqrt{P^2 + Q^2}$

- **Potência Ativa (Média)** $[\text{W}]$

  $\displaystyle P = |S| \cdot \cos(\theta_v - \theta_i) = |S| \cdot FP$  
  $\displaystyle P = \frac{V_p \cdot I_p}{2} \cdot \cos(\theta_v - \theta_i)$

- **Potência Reativa** $[\text{var}]$

  $\displaystyle Q = |S| \cdot \sin(\theta_v - \theta_i)$  
  $\displaystyle Q = \frac{V_p \cdot I_p}{2} \cdot \sin(\theta_v - \theta_i)$  
  $\displaystyle |Q| = \sqrt{|S|^2 - P^2}$ *(sinal positivo para carga indutiva, negativo para capacitiva)*

- **Fator de Potência**

  $\displaystyle FP = \frac{P}{|S|} = \cos(\theta_v - \theta_i)$



## Potência de Componentes

### Real

$$P=\frac{1}{2} I_p^2 \cdot R \space [W]$$
$$P=I_{RMS}\cdot R \space [W]$$


### Reativa

$$Q = \frac{1}{2} I_p^2\cdot Z \space [var]$$
$$Q = I_{RMS}^2\cdot Z \space [var]$$

---

### Complexa

$$S=\frac{1}{2} V_{RMS}\cdot I_{RMS}^* \space [VA]$$
$$S=V_{RMS}\cdot I_{RMS}^* \space [VA]$$

### Aparente

$$|S|=\sqrt{P^2 + Q^2} \space [VA]$$

> É o valor do $S$, mas sem escrever o ângulo

### Fator de Potência

$$FP = \frac{P}{|S|}$$
$$FP= \cos(\theta_v - \theta_i)$$

> É o ângulo de $Z_{eq}$