# Simple Code Examples

### Here are few demonstrations of Quantarhei usage

* [[Creating a Hamiltonian of a two level molecule|Two-level Molecule]]
* [[Creating a dimer of two-level molecules|Dimer of two-level molecules]]

#### Creating a Hamiltonian of a two level molecule:

    # This is one of the ways to import Quantarhei package
    import quantarhei as qr

    # We create a molecule with two states and energies 0.0 and 1.0
    # (we will discuss units of energy used in Quanterhei elsewhere)
    en = [0.0 1.0]
    M = qr.Molecule("My first two-level molecule",en)

    # This returns an object which represents the Hamiltonian operator
    # of the molecule.
    H = M.get_Hamiltonian()
   
    # all objects are printable
    print(H)

This will produce:

    quantarhei.Hamiltonian object
    =============================
    data = 
    [[ 0.  0.]
     [ 0.  1.]]    

#### Creating a dimer of two-level molecules

    # This is a preferred way to import Quantarhei
    # You have a full control over what is imported
    from quantarhei import Molecule, Aggregate
    
    # We create two molecules with the same energies
    en = [0.0 1.0]
    m1 = Molecule("Mol1",en)
    m2 = Molecule("Mol2",en)

    # We create an Aggregate object
    ag = Aggregate("Homodimer")

    # and add the molecules to it
    ag.add_Molecule(m1)
    ag.add_Molecule(m2)

    # we set resonance interaction between excited states of the molecules
    ag.set_resonance_coupling(0,1,0.1)

    # Aggregate object has to be built before it is used
    ag.build()

    # This time we ask the Aggregate to give us Hamiltonian
    H = ag.get_Hamiltonian()

    # and we print it
    print(H)

This results in

    quantarhei.Hamiltonian object
    =============================
    data = 
    [[ 0.   0.   0. ]
     [ 0.   1.   0.1]
     [ 0.   0.1  1. ]]

By default, Quantarhei Aggregate object builds a Hamiltonian of an aggregate of molecules using maximum one excited state per molecule. This is a so-called Frenkel exciton Hamiltonian in single exciton approximation.
