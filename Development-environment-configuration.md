Pilas Bloques architecture (as of August 2020) depends on several projects:

![](imagenes/development/main.png)
![](imagenes/development/proceds.png)

To develop Pilas Bloques it is recommended to clone all these repos in the same folder:

**Contribution note**: If you are going to perform open source contributions in the form of Pull Requests to Pilas Bloques, you might want to fork the repos and clone your own fork. That way you have full control over commits to your repos, and then perform the pull requests to the main projects.

These examples clone the original repo using ssh, but it would be simmilar with https and your own fork.

```bash
mkdir pilasbloques
cd pilasbloques
git clone git@github.com:Program-AR/pilas-bloques.git # Main app
git clone git@github.com:Program-AR/pilas-bloques-exercises.git # Characters, Behaviours and Scenarios
git clone git@github.com:Program-AR/ember-blockly.git # Helper methods for creating blocks in pilas-bloques
# Optionally:
git clone git@github.com:Program-AR/pilasweb.git # Gaming Framework
git clone git@github.com:Program-AR/proceds-blockly.git # Pimped Procedure Blocks 
git clone git@github.com:Program-AR/blockly-package.git # Blockly project proxy, soon to be deprecated
```