.. highlight:: none

.. _acpi-namespace:

ACPI Namespace
------------------------

For all Definition Blocks, the system maintains a single hierarchical
namespace that it uses to refer to objects. All Definition Blocks load
into the same namespace. Although this allows one Definition Block to
reference objects and data from another (thus enabling interaction), it
also means that OEMs must take care to avoid any naming
collisions. For the most part, since the name space is hierarchical, 
typically the bulk of a dynamic definition file will load into a different 
part of the hierarchy. The root of the name space and certain locations where 
interaction is being designed are the areas in which extra care must be taken.

A name collision in an attempt to load a Definition Block is considered fatal.
The contents of the namespace changes only on a load operation.

The namespace is hierarchical in nature, with each name allowing a
collection of names "below" it. The following naming conventions apply
to all names:

-  All names are a fixed 32 bits.
-  The first byte of a name is inclusive of: 'A'-'Z', '_', (0x41-0x5A,
   0x5F).
-  The remaining three bytes of a name are inclusive of: 'A'-'Z',
   '0'-'9', '_', (0x41-0x5A, 0x30-0x39, 0x5F).
-  By convention, when an ASL compiler pads a name shorter than 4
   characters, it is done so with trailing underscores ('_'). See the
   language definition for AML NameSeg in the ASL Reference chapter.
-  Names beginning with '_' are reserved by this specification.
   Definition Blocks can only use names beginning with '_' as defined by
   this specification.
-  A name proceeded with '\' causes the name to refer to the root of the
   namespace ('\' is not part of the 32-bit fixed-length name).
-  A name proceeded with '^' causes the name to refer to the parent of
   the current namespace ('^' is not part of the 32-bit fixed-length
   name).

Except for names preceded with a '\', the current namespace determines
where in the namespace hierarchy a name being created goes and where a
name being referenced is found. A name is located by finding the
matching name in the current namespace, and then in the parent
namespace. If the parent namespace does not contain the name, the search
continues recursively upwards until either the name is found or the
namespace does not have a parent (the root of the namespace). 
This indicates that the name is not found - unless the operation being 
performed is explicitly prepared for failure in name resolution, this is 
considered an error and may cause the system to stop working.

An attempt to access names in the parent of the root will result in the
name not being found.

There are two types of namespace paths: an absolute namespace path (that
is, one that starts with a '\' prefix), and a relative namespace path
(that is, one that is relative to the current namespace). The namespace
search rules discussed above, only apply to single NameSeg paths, which
is a relative namespace path. For those relative name paths that contain
multiple NameSegs or Parent Prefixes, '^', the search rules do not
apply. If the search rules do not apply to a relative namespace path,
the namespace object is looked up relative to the current namespace. For
example::

  ABCD        //search rules apply
  ^ABCD       //search rules do not apply
  XYZ.ABCD    //search rules do not apply
  \\XYZ.ABCD  //search rules do not apply

All name references use a 32-bit fixed-length name or use a Name
Extension prefix to concatenate multiple 32-bit fixed-length name
components together. This is useful for referring to the name of an
object, such as a control method, that is not in the scope of the
current namespace.

Namepaths are used primarily for two purposes:

-  To reference an existing object. In this case, all NameSegs within the Namepath must already exist.
-  To create a new object. For example::

       Device (XYZ.ABCD) {...}
       OperationRegion (\XYZ.ABCD, SystemMemory, 0, 0x200)

Each of these declarations is intended to create a new object with the
name ABCD according the following rules:

-  Object XYZ must already exist for the ABCD object to be created
-  If XYZ does not exist, that will cause a fatal error

In general, it is only the final Nameseg that will be used as the name
of the new object. If any other Nameseg along the Namepath does not
exist, it is a fatal error. In this sense, the Namepath is similar to a
file pathname in a filesystem consisting of some number of existing
directories followed by a final filename.

The figure below shows a sample of the ACPI namespace after a
Differentiated Definition Block has been loaded.

.. figure:: Images/Example_ACPI_namespace.PNG
   :name: example-acpi-namespace
   :scale: 80 %

   Example ACPI NameSpace

Care must be taken when accessing namespace objects using a relative
single segment name because of the namespace search rules. An attempt to
access a relative object recurses toward the root until the object is
found or the root is encountered. This can cause unintentional results.
For example, using the namespace described in Figure 5.5, attempting to
access a \_CRS named object from within the \\_SB_.PCI0.IDE0 will have
different results depending on if an absolute or relative path name is
used. If an absolute pathname is specified (\_SB_.PCI0.IDE0._CRS) an
error will result since the object does not exist. Access using a single
segment name (_CRS) will actually access the \\_SB_.PCI0._CRS object.
Notice that the access will occur successfully with no errors.


.. _predefined-root-namespaces:

Predefined Root Namespaces
###########################

The following namespaces are defined under the namespace root.

.. list-table:: **Namespaces Defined Under the Namespace Root**
   :name: namespaces-defined-under-the-namespace-root
   :widths: 25 75
         
   - 
      - Name
      - Description
   - 
      - \\_GPE
      - General events in GPE register block.
   - 
      - \\_PR
      - ACPI 1.0 Processor Namespace. ACPI 1.0 requires all
        Processor objects to be defined under this namespace.
        ACPI 2.0 and later allow Processor object definitions
        under the \\_SB namespace. Platforms may maintain the
        \\_PR namespace for compatibility with ACPI 1.0 operating
        systems, but it is otherwise deprecated. see the
        compatibility note in *Processor Local x2APIC Structure*.
        An ACPI-compatible namespace may define Processor objects
        in either the \\_SB or \\_PR scope but not both.
        For more information about defining Processor objects,
        see Processor Configuration and Control. 
   - 
      - \\_SB
      - All Device/Bus Objects are defined under this namespace.
   - 
      - \\_SI
      - System indicator objects are defined under this namespace.
        For more information about defining system indicators,
        see \\_SI System Indicators. 
   - 
      - \\_TZ
      - ACPI 1.0 Thermal Zone namespace. ACPI 1.0 requires all
        Thermal Zone objects to be defined under this namespace.
        Thermal Zone object definitions may now be defined under
        the \\_SB namespace. ACPI-compatible systems may maintain
        the \\_TZ namespace for compatibility with ACPI 1.0
        operating systems. An ACPI-compatible namespace may
        define Thermal Zone objects in either the \\_SB or \\_TZ
        scope but not both.
        For more information about defining Thermal Zone objects,
        see Thermal Management. 


.. _objects:

Objects
########

All objects, except locals, have a global scope. Local data objects have
a per-invocation scope and lifetime and are used to process the current
invocation from beginning to end.

The contents of objects vary greatly. Nevertheless, most objects refer
to data variables of any supported data type, a control method, or
system software-provided functions.

Objects may contain a revision field. Successive ACPI specifications
define object revisions so that they are backwards compatible with OSPM
implementations that support previous specifications / object revisions.
New object fields are added at the end of previous object definitions.
OSPM interprets objects according to the revision number it supports
including all earlier revisions. As such, OSPM expects that an object's
length can be greater than or equal to the length of the known object
revision. When evaluating objects with revision numbers greater than
that known by OSPM, OSPM ignores internal object fields values that are
beyond the defined object field range for the known revision.
