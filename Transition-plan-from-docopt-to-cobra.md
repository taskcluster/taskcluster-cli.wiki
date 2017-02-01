Here is the plan I'll be following to move us from **[docopt](https://github.com/docopt/docopt)** to **[cobra](https://github.com/spf13/cobra)**. I've been trying to come up with something that won't break things (though it might disable a few) as it moves.

Each step should be one branch and one pull request, and each doesn't start until the previous is approved and merged.

**1. Move the configuration over**

I haven't heavily looked at how the configuration is managed, but I know that in the interface `CommandProvider` we are required to implement a function called `ConfigOptions()` and that the requested configuration is passed as a parameter to `Execute()`. In the new system, configuration will have to be accessed from a separate package and will not be integrated into the command-subcommand system.

This step will involve moving the configuration to someplace else, and shouldn't impede on anyone's work as I'll leave the old configuration system in place until everything is migrated.

**2. Install cobra and port the `slugid` command**

There I will be installing cobra. This means I will have to disable docopt, and so a bunch of commands will break. Although I will take the occasion to port `slugid` and `help` to serve as examples.

Once we merge this, your commands will be there but will be inactive. You will have to port them in the new format and everything should work again. There will be instructions on how to do that. We'll slowly re-enable all functions of taskcluster.

**3. Port all the commands**

I kind of explained this in the previous step.

This can be done in one shot or we can have everyone port their own stuff (based on the assumption that you know your stuff better than everyone else).

**4. Clean up**

We'll drop docopt and remove all old things and references and such and such. Shouldn't impede anyone's work at this point.