\# Testrapport – model versie 1



Onderwerp: School spullen

Klassen: potlood, pen, gum

Aantal trainingsfoto's: potlood 132, gum 180, pen 142,



| #  | Bestand       | Wat staat erop? | Label model | Zekerheid | Goed/fout |

|----|---------------|-----------------|-------------|-----------|-----------|

| 1  | potlood\_(1)   | potlood         | pen         | 68%       | fout      |

| 2  | potlood\_(2)   | potlood         | potlood     | 95%       | goed      |

| 3  | potlood\_(3)   | potlood         | potlood     | 100%      | goed      |

| 4  | potlood\_(4)   | potlood         | potlood     | 100%      | goed      |

| 5  | potlood\_(5)   | potlood         | potlood     | 100%      | goed      |

| 6  | potlood\_(6)   | potlood         | potlood     | 100%      | goed      |

| 7  | potlood\_(7)   | potlood         | potlood     | 100%      | goed      |

| 8  | pen\_(1)       | pen             | pen         | 98%       | goed      |

| 9  | pen\_(2)       | pen             | gum         | 43%       | fout      |

| 10 | pen\_(3)       | pen             | pen         | 68%       | goed      |

| 11 | pen\_(4)       | pen             | pen         | 99%       | goed      |

| 12 | pen\_(5)       | pen             | pen         | 91%       | goed      |

| 13 | pen\_(6)       | pen             | pen         | 79%       | goed      |

| 14 | pen\_(7)       | pen             | pen         | 100%      | goed      |

| 15 | gum\_(1)       | gum             | gum         | 55%       | goed      |

| 16 | gum\_(2)       | gum             | potlood     | 71%       | fout      |

| 17 | gum\_(3)       | gum             | gum         | 100%      | goed      |

| 18 | gum\_(4)       | gum             | gum         | 100%      | goed      |

| 19 | gum\_(5)       | gum             | gum         | 100%      | goed      |

| 20 | gum\_(6)       | gum             | gum         | 100%      | goed      |



Aantal goed: 17 van de 20

Score: 85%



\## Wat ging er fout?

weet niet echt wat is precies de probleem,

potlood\_(1) was alleen in de lucht en heeft een similair form van de pen, dus mischien dacht de AI dat het was een pen vanwege de form of richting dat de potlood wees.

pen\_(2) gum had het meest met 43% maar pen was in tweede met 35%. mischien was het vanwege de hand? of mischien de achtergrond.

gum\_(2) het enige idea dat ik heb is dat de hand in een positie dat de training data niet had.

\## 2 verbeteringen voor versie 2

1, model dacht dat potlood pen was mogelijk vanwege de richting die het wees, dus meer training data met potlood dat wees in andere directie, 

2, model dacht dat gum was potlood mogelijk vanwege de hand positie, dus meer training data met gum in andere hand positie

