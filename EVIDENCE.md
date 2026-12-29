# What was found: General model api

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 1 out of 5. **Has anyone done it?** Taken.

## Signs anyone wants it
There is supplier activity and some named users, but little proof of paying demand. Dream Labs names 13 beta-test partners including Scale AI, Hugging Face and AgiBot (https://dreamlabs.ai/research/dream-1/), and Odyssey says Flexion built humanoid controls on its model (https://odyssey.systems/meet-odyssey-3). Against this, DeepInfra's page data marks both of its hosted Cosmos 3 world models as deprecated on 2 October 2026, about four months after adding them, and points users to a video generator (https://deepinfra.com/models/world-model); no reason is given.

## Who might pay
Small robot makers and labs without the money or staff to train their own model, and self-driving teams needing rare road scenes.

## What the second check changed
The status holds, and the idea is more taken than the first answer said. It listed self-serve tuning as missing, but Dream Labs' documentation shows upload, tune and run steps, with official prices of $0.20 a training step, or $200 for 1,000 steps. The first answer had that price only from a third party. It also missed Runway's service that predicts video from robot actions, offered by request since December 2025, with tuning access through its developer portal. For specialist models, One Robot builds task-specific world models for textiles and box folding, but as a single supplier and not a marketplace. One correction to the first answer: 'minutes of data' is true for similar two-armed robots, while very different ones needed 77 and 98 minutes. Promise stays at 1 because funded labs sell it and strong open models are free to tune.

## Closest matches
- [Dream Labs fine-tuning service](https://docs.dreamlabs.ai/fine-tuning/) (company, near): Lets a customer upload robot recordings, pay $0.20 per training step and run the tuned model; the documentation says this teaches the model a new robot body and does not promise that a task will work.
- [Runway GWM-1 Robotics](https://runway.com/research/introducing-runway-gwm-1) (company, same): Offers, by request, a Python kit for a robot world model that predicts video from robot actions, and points to its developer portal for tuning access.
- [Runway Praxis-1](https://runway.com/product/robotics) (company, near): Gives away a model that turns video training into robot actions, with free weights and tuning code for commercial use, which strengthens the simple alternative of tuning an open model yourself.
- [NVIDIA Cosmos 3 on Amazon's cloud](https://aws.amazon.com/blogs/physical-ai/nvidia-cosmos-3-on-aws-omnimodal-world-models-for-physical-ai/) (company, near): Shows customers how to tune Cosmos 3 for their own tasks and robots on Amazon's training service and then run it as a managed service; the customer still runs the tuning work.
- [One Robot](https://www.ycombinator.com/companies/one-robot) (company, near): Builds task-specific world models from robot data for hard jobs such as textiles and box folding, used for training and testing robots.
- [Dream Labs Dream-1](https://dreamlabs.ai/research/dream-1/) (company, same): Offers a public API, from $3 an hour, to a general model that controls two-armed robots it has not seen before, plus a tuning service shown adapting to two robots from five minutes of data each; the example code returns robot actions, not predictions to inspect.
- [Odyssey-3](https://odyssey.systems/meet-odyssey-3) (company, same): A general world model offered to robot, humanoid, car and drone developers as a base to adapt; the company reports robot arms trained with tens of hours of demonstrations and a car with 20 hours, and access is by getting in touch.
- [Decart Oasis 3](https://decart.ai/publications/introducing-oasis-3-first-interactive-world-model-for-physical-ai) (company, near): A world model called through an API that generates live three-camera driving scenes responding to a vehicle's actions; Decart's pricing page lists the preview at $0.02 a second.
- [OpenRobotics world-model catalogue](https://openrobotics.dev/models/category/world-models) (company, near): Rents 47 open world models by the clip or call, both general ones and narrower ones such as a touch model and a driving model, which is close to the marketplace version of this idea, though I saw no way for outside sellers to list and earn.
- [Physical Intelligence API beta](https://www.aipricing.guru/news/physical-intelligence-api-beta-pricing-impact-october-2026/) (company, loose): Third-party report that the company opened a waitlisted service to upload robot data, tune its robot model and run it remotely, with no public price; this is a robot control model, not a world model.

## Turned out not to match
- Dream Labs Dream-1 as a 'same' match: it predicts video internally, but the documented service returns robot actions only, so a buyer cannot ask it what happens next; 'near' is fairer.
- Physical Intelligence: a robot-control model, not a world model, and known only from a third-party report.
- OpenRobotics: rents many separate open models, not one general model that adapts from a few examples.

## World model companies whose pages mention it
- [Dream Labs (Dream-1 robot model)](https://dreamlabs.ai/research/dream-1/) (sells it): One general world-action model is available through a public API with hourly pricing, and customers can adapt it with their own recordings; it currently covers two-armed robots with simple grippers.
- [Baseten](https://www.baseten.co/library/cosmos3-nano/) (sells it): Customers can deploy NVIDIA's 8B Cosmos 3 Nano on a dedicated GPU and call it by API, including a mode that predicts video from a starting view plus actions; it does not describe adapting the model with a few examples.
- [World Labs](https://www.worldlabs.ai/blog/announcing-the-world-api) (sells it): A public API takes text, images or video and returns a full 3D world on request; adapting the model with a few examples is not claimed, so only the rental half matches.
- [Odyssey](https://odyssey.ml/partner) (sells it): Offers one pretrained world model, available now, that a customer can teach a new machine or task with tens of hours of data; the site also has a 'Get API Access' link.
- [Decart](https://decart.ai/oasis) (sells it): It rents Oasis 3 through an API and says it will work with customers who want to adapt it to their own data; for now it covers driving only, and adapting it is by arrangement, not from a few examples.
- [PixVerse](https://pixverse.ai/en/blog/pixverse-r1-720p-real-time-video-api-partner-program) (announced only): In February 2026 it opened a waitlist for approved partners to use its live world model R1 through an API, before commercial prices were set; adapting the model with examples is not mentioned.
- [Runway](https://runway.com/research/introducing-runway-gwm-1) (sells it): It offers a Python kit for its robotics world-model API that generates video from robot actions, with fine-tuning access through its developer portal.
- [Inverse Matrix Technology (Physis)](https://eu.36kr.com/en/p/3826129009234824) (announced only): The founder says each industry will in time call the base model through an API and adapt it to its own use; this is a stated future, and no API was seen.
- [Reactor](https://www.reactor.inc/models) (sells it): It rents general world models such as Genie 4, LingBot World 2 and Cosmos3 Nano Sim by the minute or second; adapting a model to a customer's data is offered only for Praxis-1, by talking to the team.
- [Physis (Inverse Matrix)](https://eu.36kr.com/en/p/3826129009234824) (announced only): The founder expects each industry use to call the base model through an API in future, in the way software firms use cloud providers today.
- [Nebius](https://nebius.com/blog/posts/run-physical-ai-workflows-not-glue-code) (sells it, partly): Partial match: the Workbench offers NVIDIA's Cosmos world model as a one-click deployment with an API, mainly for making synthetic training video; it is NVIDIA's model, and adapting it from a few examples is not mentioned.

## LLM companies it came from
OpenAI, xAI, Anthropic, Monid, Cowboy, Orthogonal, Weilaishi Intelligence
