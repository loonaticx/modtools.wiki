# Anatomy of a Basic Extension

```python
# These three lines of code is *almost* everything required to create a new headless instance.
from modtools.modbase import ModularStart
from modtools.modbase.ModularBase import ModularBase
base = ModularBase(headless=False, wantHotkeys=False)
 
# COMPLETELY OPTIONAL MODULES #
# Note that some functions/classes will not work without some of these calls.
base.initCR()  # ClientRepository (integral to have for any DistributedObject)
base.initCTrav()  # Collision Traverser, important if you have any actors that respect a collision system
base.initShadowTrav()  # Shadow Traverser, important for respecting shadow and ground bins.
base.generateLocalAvatar()  # Create a controllable localAvatar; requires the CR to be init already
# See ModularBase for more init functions.
# # # # # # # # # # # # # # # #

# Load in a playground we can run around in!
playground = loader.loadModel("phase_4/models/neighborhoods/toontown_central.bam")
playground.reparentTo(render)
 
# This line of code MUST be put on the very last line of the file.
base.run()
```

# Working with DistributedObjects
Some DistributedObjects can be generated pretty easily if they don't have a complex setup. Others may require manual defining of values before calling the next function (like ``generate()``).

Often you will need to set the doId value (and sometimes other base variables) after initializing the class. Here's an example extension for generating a DO:
```python
# Import the prereqs, and define our base
from modtools.modbase import ModularStart
from modtools.modbase.ModularBase import ModularBase
base = ModularBase(headless=False, wantHotkeys=False)
 
base.initCR()  # defines base.cr, do this before importing any custom DO stuff
 
from toontown.suit import DistributedBossbotBoss
dbb = DistributedBossbotBoss.DistributedBossbotBoss(base.cr)
dbb.doId = 1
dbb.loadEnvironment()

# Required
base.run()
```

## Dealing with DClasses
Many DistributedObjects have a ``dclass`` attribute defined to them by the AI. Since we don't have an AI, we usually have to define it ourselves. Here is a sample snippet on configuring a DO's ``dclass`` attribute:
```python
# Generating the localAvatar's dclass example:
# ...
base.generateLocalAvatar()
base.localAvatar.dclass = base.cr.dclassesByName['DistributedToon']
 
# Generating a DistributedTargetGame instance example:
from toontown.minigame.DistributedTargetGame import DistributedTargetGame
# ...
targetClient = DistributedTargetGame(base.cr)
# ...
targetClient.dclass = base.cr.dclassesByName['DistributedTargetGame']
```


