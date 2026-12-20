# Veille du portfolio v5

## 1 Mes sources :

| Source | Langue | Famille | Pourquoi je les suis |

- Node.js | Source en Anglais | Officielle | les versions LTS et les correctifs de sécurité |

- Vite.dev | Source en Anglais | Officielle | les versions de mon outil de construction |

- CERT-FR | Source en Français | Sécurité | les failles des logiciels que j'utilise |

- MDN Web Docs | Source en Français | Officielle | Source officielle et fiable pour vérifier la syntaxe, la compatibilité navigateurs et les standards du web (HTML, CSS, JS) |

- Tailwindcss.com | Source en Anglais | Officielle | Documentation officielle et à jour pour maîtriser les classes utilitaires, la configuration et le responsive design avec Tailwind CSS |

## 2 Mon outil de collecte :

Lecteur de flux RSS Feedly (version gratuite), pour centraliser toutes mes sources au même endroit sans surcharger ma boîte mail.

Sources suivies : Node.js (blog officiel), Vite.dev (blog / releases), CERT-FR (flux RSS alertes sécurité), MDN Web Docs (blog officiel) et Tailwindcss.com (blog officiel).

Chaque lundi et jeudi de 18h00 à 18h30 : 10 min de tri rapide des titres (en priorité sécurité CERT-FR et Node.js), 15 min de lecture ciblée sur mes technos front-end (HTML/CSS/Tailwind/Vite) et 5 min de prise de notes synthétiques.

## Ma première fiche de veille :

- **Outil concerné** : Node.js 26.15.1
- **Type** : Correction d'une vulnérabilité critique
- **Source** : https://nodejs.org/
- **Date** : Node.js la annoncé le 17 déccembre 2026, lu le 20 décembre 2026
- **Résumé** : Node.js 26.15.1 corrige une vulnérabilité critique de corruption de mémoire JSON.parse()qui affectait toutes les versions antérieures de la ligne 26.x.

JSON.parse()Ce problème est implémenté par V8, le moteur JavaScript intégré à Node.js. L'équipe V8 l'avait déjà corrigé en amont. Node.js 26.15.1 intègre ce correctif à la branche 26.x.

Node.js 24 et 22 ne sont pas concernés. Ils utilisent des versions plus anciennes de V8 qui ne contiennent pas le code en cause ; aucune action n’est donc nécessaire à ce niveau.

Un attaquant distant non authentifié capable d'envoyer du JSON à une application Node.js 26 peut faire planter le processus et, comme cela a été démontré au projet, exécuter du code arbitraire sur le serveur.

Si vous utilisez Node.js 26, mettez à jour vers la version 26.15.1 ou ultérieure.

- **Ce que cela change pour moi** : Rien car je n'utilise pas cette version

## Audit le 10/12/2026

Résultat :
PS C:\dev\portfolio-v5> npm audit
found 0 vulnerabilities

Aucune vulnérabilité dans mon projet
