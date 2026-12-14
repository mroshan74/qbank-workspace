# GPT upload test: 10 questions per topic (six topics)

Part of [../learning-content-poc.md](../learning-content-poc.md) (Q7). Used in POC 5.

## How the test runs

1. Upload one PDF (one topic, one language, one engine) to a fresh GPT chat with no other context.
2. Ask: *"Answer only from the uploaded document. If it does not say, reply NOT IN DOCUMENT."* Then the ten questions, in English, for both the Malayalam and the English PDF: an English question about a Malayalam PDF tests that the GPT can actually read the Malayalam text.
3. Score each answer against **what the reviewed note says** (its source JSON), not against the key below. The key is the expected fact; if the note lacks it, the question scores against Q1 (coverage), not Q7 (readability).
4. Question 10 of each topic asks the GPT to **copy a Malayalam term exactly as printed**. It is compared character by character with the source after NFC normalisation, the sharpest check of the text layer.

**Q7 passes for a PDF** when every question whose answer the note holds is answered correctly, and question 10 matches exactly.

## Aqua regia

1. In what ratio, and by what measure, are the two acids mixed? (3 : 1 concentrated HCl to concentrated HNO₃, by volume)
2. Why is it called aqua regia? ("Royal water"; it dissolves the noble or "royal" metals gold and platinum)
3. What does the nitric acid do to gold? (Oxidises it to Au³⁺)
4. What do the chloride ions do? (Bind Au³⁺ as [AuCl₄]⁻, which pulls the reaction forward)
5. What is the product when gold dissolves? (HAuCl₄, hydrogen tetrachloroaurate(III), chloroauric acid)
6. Why is fresh aqua regia yellow-orange? (It forms nitrosyl chloride and chlorine)
7. Which metal is not readily dissolved, and why? (Silver: an insoluble AgCl layer protects it)
8. What is reverse aqua regia? (3 parts HNO₃ to 1 part HCl, Lefort solution)
9. What happened in 1940 in Copenhagen? (George de Hevesy dissolved the Nobel medals of von Laue and Franck to hide them)
10. Copy exactly the Malayalam name the note uses for aqua regia.

## Gas laws

1. What does Boyle's law relate, and what is kept constant? (Pressure and volume, inversely; temperature and amount constant)
2. What does Charles's law relate, and in what unit is temperature taken? (Volume and temperature, directly; kelvin)
3. A gas occupies 15 L at 40 atm. What is its volume at 60 atm? (10 L)
4. Which law explains a tyre bursting on a hot day? (Gay-Lussac's pressure law)
5. What is the molar volume of a gas at 273 K and 1 atm? (22.4 L)
6. Write the ideal gas equation and the value of R. (PV = nRT; 8.314 J K⁻¹ mol⁻¹)
7. When do real gases deviate most from the gas laws? (High pressure, low temperature)
8. What is the compressibility factor of an ideal gas? (Z = 1)
9. How much faster does hydrogen diffuse than oxygen? (4 times)
10. Copy exactly the Malayalam name the note uses for Boyle's law.

## pH

1. Who introduced pH, and when? (S. P. L. Sørensen, 1909)
2. Write the definition of pH. (pH = −log[H⁺])
3. If pH falls from 5 to 3, what happens to [H⁺]? (It rises 100 times)
4. What is the pH of a 0.001 M HCl solution? (3)
5. What is the pH of human blood? (About 7.4)
6. Below what pH is rain called acid rain? (5.6)
7. Below what pH in the mouth does tooth decay begin? (5.5)
8. What colour is phenolphthalein in acid and in base? (Colourless; pink)
9. Which acid is in an ant sting, and what is rubbed on it? (Methanoic or formic acid; baking soda)
10. Copy exactly the Malayalam word the note uses for "indicator".

## Allotropy

1. What is allotropy? (One element in forms with different structures and physical properties)
2. Which allotrope of carbon is the most stable? (Graphite)
3. Why does graphite conduct electricity? (One free, delocalised electron per carbon)
4. Who found fullerene C₆₀, and when? (Kroto, Curl and Smalley, 1985)
5. Who won the Nobel Prize for graphene, and in which year and field? (Geim and Novoselov, Physics 2010)
6. Above what temperature does rhombic sulphur become monoclinic? (369 K)
7. Which phosphorus is stored under water? (White phosphorus)
8. Which Group 15 element shows no allotropy? (Nitrogen)
9. Which allotrope of oxygen absorbs ultraviolet light high in the atmosphere? (Ozone)
10. Copy exactly the Malayalam word the note uses for "allotropy".

## Alloys

1. What is brass made of? (Copper and zinc)
2. What is bronze made of? (Copper and tin)
3. What is German silver made of, and does it contain silver? (Copper, zinc, nickel; no silver)
4. What is an amalgam? (An alloy containing mercury)
5. What is solder made of, and why is it used to join wires? (Lead and tin; low melting point)
6. What is nichrome used for? (Heating elements)
7. Why is invar used in clock pendulums? (It hardly expands with heat)
8. What is duralumin used for? (Aircraft bodies)
9. What does "916" on jewellery mean? (22-carat gold, 91.6% gold)
10. Copy exactly the Malayalam name the note uses for Kerala's GI-tagged metal mirror.

## Salts (least covered)

1. What decides whether a salt's solution is acidic, basic or neutral? (The strength of the acid and base it comes from; it takes after the stronger parent)
2. Is a solution of potassium acetate acidic, basic or neutral, and why? (Basic: weak acid with a strong base; acetate hydrolyses and leaves OH⁻)
3. Is ammonium chloride solution acidic or basic? (Acidic, pH below 7)
4. What is the pH of a sodium chloride solution? (7, neutral)
5. What is the formula of baking soda, and one use? (NaHCO₃; baking powder, antacid or fire extinguishers)
6. What is the formula of washing soda, and one use? (Na₂CO₃·10H₂O; removing permanent hardness of water)
7. What is bleaching powder used for? (Disinfecting drinking water, bleaching)
8. What is Plaster of Paris made from, and its formula? (Heating gypsum; CaSO₄·½H₂O)
9. Why is blue vitriol blue? (Water of crystallisation)
10. Copy exactly the Malayalam word the note uses for "salt" (the chemistry term).
