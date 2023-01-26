## What is the Evolutionary Poster Composer?
The **[Evolutionary Poster Composer](https://cdv.dei.uc.pt/evoposter/) (`evo-poster`)** is a computational design system for the automatic generation of poster designs based on a Genetic Algorithm. 

This way, the purposed system computationally emulates the workflow of traditional [letterpress print houses](https://en.wikipedia.org/wiki/Letterpress_printing) in the 19th century. The typesetting method of these print houses was slightly different from the typical contemporary Graphic Design processes. At the time, letterpress designers created posters while trying to fill a matrix, often in collaboration with the client. The design decisions of these designers were very pragmatic: extensive sentences were composed in condensed typefaces, and short sentences were composed in extended typefaces. Also, the most important parts of the content were emphasized.

## What is `evo-poster` for?
Evo-poster is designed to enable the autonomous generation of poster design with __exploration__, __automation__, and __visualization__ purposes. From a given content (including text and imagery), the purposed system can generate and evolve poster designs taking into consideration aesthetically and semantics features of the content. The system is also able to identify the most important parts of content and highlight them on the outputs.

The designed [users' stories and scenarios]() clarify the archetypical uses for this system.

## How Does `evo-poster` Accomplish Its Goals?

`evo-poster` do this by: 

- [ 🚧 ] using an emotional-recognition approach able __to identify the emotions related to input text__ (either to global level or line) and __identify the most important parts__ of the given considering, that the most important parts of the content were that have more emotions related to it;
- [ ⚠️ ] __generating poster designs__ (composed of imagery and text) and allowing the modification of their visual features in a dedicated interface; 
- [ ⚠️ ] __evolve the visual features of posters__ taking into consideration a set of typographic aesthetical measures and semantics of text.

### Tentative System workflow
The development of the proposed system comprises the development of four modules:
- __Textual Analysis__ Module (responsible for the emotional recognition and sentence tokenizer of input text);
- __Generator__ Module (responsible for the generation of poster designs);
- __Evaluator__ Module (responsible for the evaluation of poster designs);
- __Evolutionary__ Module (responsible for the emotional recognition and sentence tokenizer of input text).

The following image presents a tentative workflow for the system (v160122). One may access to editable version [here](https://miro.com/app/board/uXjVPyYiVO0=/?share_link_id=967513343096).

<img src="https://github.com/sergiomrebelo/evo-poster/blob/main/res/workflow.jpg" width="700">



## System Development Milestones

* Development and evaluation of the [Textual Analysis](https://github.com/sergiomrebelo/evo-poster/milestone/1) module;
* Development and evaluation of the [Generator](https://github.com/sergiomrebelo/evo-poster/milestone/2) module;
* Development and evaluation of the [Evaluator](https://github.com/sergiomrebelo/evo-poster/milestone/3) module;
* Development and evaluation of the [Evolutionary](https://github.com/sergiomrebelo/evo-poster/milestone/4) module.


