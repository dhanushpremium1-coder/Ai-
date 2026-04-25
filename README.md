# Name: Dhanush S
# Reg No: RA2411026050076

from z3 import *

def solve_crypt():
    s = Solver()

    # Variables
    S,E,N,D,M,O,R,Y = Ints('S E N D M O R Y')

    letters = [S,E,N,D,M,O,R,Y]

    # Constraints
    for l in letters:
        s.add(l >= 0, l <= 9)

    s.add(Distinct(letters))
    s.add(S != 0, M != 0)

    # Equation: SEND + MORE = MONEY
    send  = 1000*S + 100*E + 10*N + D
    more  = 1000*M + 100*O + 10*R + E
    money = 10000*M + 1000*O + 100*N + 10*E + Y

    s.add(send + more == money)

    if s.check() == sat:
        m = s.model()
        print("Solution:")
        for l in letters:
            print(f"{l} = {m[l]}")
    else:
        print("No solution")

solve_crypt()
