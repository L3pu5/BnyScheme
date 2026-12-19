# BnyScheme
BnyScheme (short for Bunny's Nutritional Information Scheme (I, L3pu5, am Bunny from the Internet living in Australia and loving computers); pronounced; 'Bnoi's Scheme' or 'BnoiScheme') is a scheme for shorthand nutritional information. BnyScheme aims to textually represent nutirtional information in products in an easily encodable fashion such that QR codes can be created to shorthand implement the scheme and text can be used to quickly convey nutritional information. BnyScheme is intended to be read as a text vector. 

## Example

The following QRCode is a correct implementation of BnyScheme to render the nutritional information of a Musashi Protein Crisp Bar Choc Peanut (60g) as provided by the nutritional information at the following url: https://www.woolworths.com.au/shop/productdetails/153164/musashi-crisp-protein-bar-chocolate-peanut

#### QRCode
![BnySchemeExample for a Musashi Crisp Protein Bar](./img/qr-musashi-crisp.png)

#### Vector
```
bny://01/!Ml/!P/!S/!So/~T/~Se/~G/E990/P20/F9.7/Fs3.4/C9.5/Sg3.6/Fi5.6/Na0.251/Sv60/
```

#### Components
| Part | Meaning |
| -- | -- |
| `01` | Version 0, control 1 (kJ, grams, vector is per-serve) |
| `!Ml/!P/!S/!So` | Contains milk, peanut, sulphites, soy |
| `~T/~Se/~G` | May contain tree nuts, sesame, gluten |
| `E990` | 990 kJ |
| `P20/F9.7/Fs3.4` | Protein 20 g, fat 9.7 g, saturated fat 3.4 g |
| `C9.5/Sg3.6/Fi5.6` | Carbohydrate 9.5 g, sugars 3.6 g, fibre 5.6 g |
| `Na0.251` | Sodium 251 mg, written in grams |
| `Sv60` | Serving size 60 g |