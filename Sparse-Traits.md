# Sparse traits

The sparse traits are a developing set of interfaces for typical sparse linear algebra operations. Development is guided by PETSc design principles. A particular focus is runtime flexibility. This means that the traits will be used as trait objects derived from a base trait.

## Crate

The crate is in the subdirectory `sparse-traits`.

## Design

Note. The design is at an early stage and highly experimental.

The fundamental object is a linear operator represented by the base trait `OperatorBase`. Every operator needs to implement this trait.
`OperatorBase` can be used as a trait object so that we can dynamically cast any struct that implements it to the type `&dyn OperatorBase`.

A struct implementing `OperatorBase` can implement different types of traits that define the abilities of the operator. So far as example behaviours we have defined the traits `AsMatVec` and `AsHermitianMatVec` to denote traits that allow the matrix vector product $Ax$ or the Hermitian product $A^Hx$.

The key to cast to those behavioural traits from `OperatorBase` are the methods `as_matvec` and `as_matvec_h`. By default they return `None`.
But if the corresponding behaviour is implemented they return `Some(&self)` with `&self` casted to `&dyn AsMatVec` or &dyn AsHermitianMatVec`.

This allows the corresponding trait methods to be called.

