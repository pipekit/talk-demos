# Demystifying an Argo Workflows Pod — And How We Stopped Needing an Init Container

[![Pipekit Logo](https://raw.githubusercontent.com/pipekit/talk-demos/main/assets/images/pipekit-logo.png)](https://pipekit.io?utm_campaign=talk-demos)


## The talk
The talk recording [can be found here](https://www.youtube.com/watch?v=qlwYCCO51fM).

The slide deck for this talk can be found [here](assets/slide-deck.pdf).

## Abstract

When Argo Workflows runs your workload, your container isn't alone in its pod. Argo wraps other containers and volumes around it to feed your code its inputs and carry the results back out, and most people never notice any of that is happening.

This talk opens up the pod. We'll look at what each piece does: how your parameters and artifacts get in before your code starts, how the outputs and logs get back out after it finishes, and the little shared filesystem Argo uses to pass it all between containers. You'll come away actually knowing what Argo does for you every time a step runs.

Then we'll get to what's changed. Every Argo pod used to begin with an init container that staged things before your work started. Kubernetes now supports image volumes, which means we can drop that init container entirely. I'll show how this new opt-in feature in Argo Workflows 4.1 works, what you get for it, and the small things worth knowing before you switch it on.

## Details
- **Event:** ArgoCon NA 2026
- **Speakers:** Alan Clucas, Pipekit & Jason Meridth, Chainguard
- **Date:** Monday, November 9, 2026
- **Time:** 10:40 MST
- **Location:** Level 2, 251 A-C, Salt Palace Convention Center, Salt Lake City
