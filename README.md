# Travaux pratiques — IA générative Visuelle

Nous étudions les principales familles de modèles génératifs visuels, de l’estimation de distributions à la génération d’images par réseaux de neurones. Les sept TP relient formulation probabiliste, apprentissage, échantillonnage et analyse des résultats.

## TP1 — Introduction aux modèles génératifs

Nous estimons des lois de Bernoulli et gaussiennes par maximum de vraisemblance, puis des mélanges de gaussiennes par EM. Nous explorons la génération d’images par covariance empirique et ACP, ainsi que les chaînes de Markov et les modèles autorégressifs d’ordres 1 et 2. Les expériences portent sur la convergence, les distributions synthétiques, les directions latentes et le lissage des transitions.

[Consulter le notebook TP1](TP1/TP1.ipynb)

## TP2 — Auto-encodeurs, VAE, CVAE et PixelCNN

Nous comparons les auto-encodeurs dense, convolutionnel et débruiteur sur FashionMNIST. Nous étudions ensuite l’ELBO, la reparamétrisation et le compromis reconstruction–KL avec un VAE et un β-VAE, puis le conditionnement par classe avec un CVAE sur MNIST. Enfin, nous implémentons les masques causaux de PixelCNN à 256 niveaux et comparons prédictions conditionnelles et génération séquentielle. Les reconstructions, interpolations, projections latentes et courbes complètent ces expériences.

[Consulter le notebook TP2](TP2/TP2.ipynb)

## TP3 — GAN et StyleGAN

### Travaux pratiques — GAN et espace latent

Nous implémentons l’apprentissage antagoniste sur le cercle, les demi-lunes et le Swiss roll, puis des GAN conditionnels denses et convolutifs sur MNIST. Un DCGAN et un LeNet5 préentraînés localement permettent d’examiner la distribution des classes synthétiques, le transfert de SVM linéaires, les directions sémantiques et les interpolations linéaire et sphérique.

[Consulter le notebook GAN et espace latent](TP3/TP3_Partie1.ipynb)

### StyleGAN — Génération d’images, styles latents et contrôle de la synthèse

Nous construisons un Mini-StyleGAN sur MNIST avec mapping Z→W, constante apprise, normalisation adaptative et injection de bruit. Nous explorons la troncature, l’interpolation dans Z et W, le style mixing et le bruit stochastique, puis discutons les limites de cette architecture pédagogique et son lien avec StyleGAN2.

[Consulter le notebook StyleGAN](TP3/TP3_Partie2.ipynb)

## TP4 — Modèles de diffusion débruiteurs probabilistes — DDPM

Nous implémentons le calendrier linéaire de bruit, le processus direct et un U-Net conditionné par embeddings temporels sinusoïdaux. Nous entraînons la prédiction du bruit sur MNIST et générons des images par processus inverse. Deux expériences avec T=100 et T=300 permettent d’étudier les pertes, le signal terminal résiduel, les trajectoires de débruitage et le coût d’échantillonnage.

[Consulter le notebook TP4](TP4/TP4.ipynb)

## TP5 — DDIM Score Based

Nous comparons l’échantillonnage DDPM et DDIM sur MNIST en faisant varier le nombre d’étapes et le paramètre η. Nous étudions le déterminisme, l’interpolation sphérique et l’inversion DDIM, puis le lien entre prédiction du bruit et score par denoising score matching sur des données 2D et des images. Enfin, nous comparons la SDE inverse, l’ODE de probabilité et un schéma prédicteur–correcteur à budget égal d’évaluations du réseau.

[Consulter le notebook TP5](TP5/TP_DDIM_Score_Based.ipynb)

## TP6 — Diffusion 3D contre GAN 3D sous contraintes de calcul

Nous préparons des chaises de ModelNet10 sous forme de grilles de voxels, puis comparons un GAN 3D avec perte hinge et normalisation spectrale à un U-Net de diffusion 3D entraîné par DDPM et échantillonné par DDIM. Un même budget de calcul permet d’étudier la qualité, la diversité, les risques de mémorisation et le coût de génération. L’évaluation utilise la distance de Chamfer, le MMD, la couverture et le 1-NNA, avec des checkpoints à 30, 60 et 120 minutes.

[Consulter le notebook TP6](TP6/TP6.ipynb)

## TP7 — Diffusion latente et génération texte-image

Nous construisons un mini-modèle texte-image sur Fashion-MNIST en associant un VAE convolutionnel, des embeddings CLIP gelés et un U-Net latent conditionné par cross-attention. Nous étudions la reconstruction, la normalisation des latents et le Classifier-Free Guidance, puis mesurons la conformité aux classes demandées avec un classifieur indépendant. L’exploration de Stable Diffusion 1.5 complète ces expériences par la variation des paramètres de génération et la comparaison de prompts en anglais, en français et en arabe.

[Consulter le notebook TP7](TP7/TP7.ipynb)

## Auteurs

- KELLAM Safeyeddine
- TOURAS Adam
- RAHMANI Salma

## Professeur

Mohammed El Hassouni
