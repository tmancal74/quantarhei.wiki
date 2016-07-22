# Simple Code Examples

### Here are few demonstrations of Quantarhei usage

#### Creating a Hamiltonian of a two level molecule:

    import quantarhei as qr

    en = [0.0 1.0]
    M = qr.Molecule("My first two-level molecule",en)

    H = M.get_Hamiltonian()

    print(H)

This will produce:

    quantarhei.Hamiltonian object
    =============================
    data = 
    [[ 0.  0.]
     [ 0.  1.]]    

#### Dimer of two two-level molecules
We also demonstrate alternative ways to import Quantarhei classes

    from quantarhei import Molecule, Aggregate
    
    en = [0.0 1.0]
    m1 = Molecule("Mol1",en)
    m2 = Molecule("Mol2",en)

    ag = Aggregate("Homodimer")
    ag.add_Molecule(m1)
    ag.add_Molecule(m2)

    ag.set_resonance_coupling(0,1,0.1)

    ag.build()

    H = ag.get_Hamiltonian()

    print(H)

This results in

    quantarhei.Hamiltonian object
    =============================
    data = 
    [[ 0.   0.   0. ]
     [ 0.   1.   0.1]
     [ 0.   0.1  1. ]]

By default, Quantarhei Aggregate object builds a Hamiltonian of an aggregate of molecules using maximum one excited state per molecule. This is a so-called Frenkel exciton Hamiltonian in single exciton approximation.

