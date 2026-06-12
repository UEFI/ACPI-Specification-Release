.. _asl-reference:

ACPI Source Language (ASL) Reference
==============================================

This section formally defines the ACPI Source Language (ASL). ASL is a
source language for defining ACPI objects including writing ACPI control
methods. OEMs and platform firmware developers define objects and write
control methods in ASL and then use a translator tool (compiler) to
generate ACPI Machine Language (AML) versions of the control methods.
For a formal definition of AML, see the :ref:`aml-specification`
chapter.

AML and ASL are different languages though they are closely related.

Every ACPI-compatible OS must support AML. A given user can define some
arbitrary source language (to replace ASL) and write a tool to translate
it to AML.

An OEM or platform firmware vendor needs to write ASL and be able to
single-step AML for debugging. (Debuggers and similar tools are expected
to be AML-level tools, not source-level tools.) An ASL translator
implementer must understand how to read ASL and generate AML. An AML
interpreter author must understand how to execute AML.

This section has two parts:

-  The ASL grammar, which is the formal ASL specification and also
   serves as a quick reference.
-  A full ASL reference, which includes for each ASL operator: the
   operator invocation syntax, the type of each argument, and a
   description of the action and use of the operator.

.. toctree::
   :titlesonly:

   asl-2.0-symbolic-operators-and-expressions
   asl-language-grammar
   asl-concepts
   asl-operator-summary
   asl-operator-summary-by-type
   asl-operator-reference
