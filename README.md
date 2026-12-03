j = "j"
n = "n"
b = "j"
while b == j:
    print("Datorn kommer att slumpa fram en kod på fyra siffror mellan 1 och 6.\nDu ska försöka gissa denna kods siffror på max 12 drag.\nEfter respektive gissning så kommer du att få en respons:\nFör varje gissad korrekt siffra på korrekt plats i koden: ✔\nFör varje gissad korrekt siffra på fel plats i koden: 🔲\nFör de siffror som inte finns med i koden ges ingen markering.\n \nExempel: om den slumpade koden är 2315\noch du gissar 3165\nså blir responsen ✔ 🔲 🔲\n \nDu får välja mellan två svårighetsnivåer:\nLättare nivå: Alla siffror är garanterat olika\nSvårare nivå: Det kan finnas upprepningar av en eller flera siffror\n")

    import random as rand


    def skriv_historik(historik):
        print("\nGissningshistorik:")
        print(f"{'Drag #':<4} {'Gissning':<15} Resultat")
        print("-" * 32)
        for nummer, gissning, resultat in historik:
            print(f"{nummer:<4} {gissning:<15} {resultat or '-'}")


    def las_gissning():
        while True:
            svar = input("\nTalen?\n")
            siffror = svar.split()
            if len(siffror) == 4 and all(
                len(siffra) == 1 and siffra in "0123456789"
                for siffra in siffror
            ):
                return [int(siffra) for siffra in siffror]
            


    nivå = int(input("Vilken svårighetsgrad vill du ha? (1 eller 2)\n"))

    if nivå == 1:
        i = 0
        a = 0
        historik = []
        tal1 = rand.sample(range(1, 7), 4)
        
        
        while i != 13:
            gissning = las_gissning()
            
            resultat = ""
            for pos in range(4):
                if gissning[pos] == tal1[pos]:
                    resultat += "✔"
                elif gissning[pos] in tal1:
                    resultat += "X"
            
            i += 1
            a += 1
            historik.append((a, " ".join(map(str, gissning)), resultat))
            skriv_historik(historik)
            
            if gissning == tal1:
                print("\nDu vann!")
                b = input("Vill du spela igen? (j/n) ").lower()
                break
            if i == 12:
                print("\nDu förlorade, du har gissat 12 gånger.")
                print(f"talet var:{tal1}")
                b = input("Vill du spela igen? (j/n) ").lower()
                break


                
            print(f"\nAntal gissningar: {a}")
            


    elif nivå == 2:
        i = 1
        a = 0
        historik = []
        facit = [rand.randint(1, 7) for _ in range(4)]
        
        
        while i != 13:
            gissning = las_gissning()
            
            facit_kvar = facit.copy()
            gissning_kvar = gissning.copy()
            
            resultat = ""
            for pos in range(4):
                if gissning[pos] == facit[pos]:
                    resultat += "✔"
                    facit_kvar[pos] = None
                    gissning_kvar[pos] = None
                    
            for pos in range(4):
                if gissning_kvar[pos] is not None and gissning_kvar[pos] in facit_kvar:
                    resultat += "X"
                    facit_kvar.remove(gissning_kvar[pos])
            
            a += 1
            historik.append((a, " ".join(map(str, gissning)), resultat))
            skriv_historik(historik)
            print(f"\nAntal gissningar: {a}")
            if gissning == facit:
                print("\nDu vann!")
                b = input("Vill du spela igen? (j/n) ").lower()
                break
            
            if i == 12:
                print("\nDu förlorade, slut på gissningar.")
                b = input("Vill du spela igen? (j/n) ").lower()
                break
            
            
            i += 1
            

        


