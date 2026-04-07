```mermaid
---
config:
    theme: dark
    look: classic
---
flowchart TB
    subgraph startingTech[Starting Tech]
        direction TB
        burnerFarmingTower[Burner Farming Tower] -->|Extraction| wheat[Wheat*]
        burnerPump[Burner Pump] -->|Extraction| water[Water]
        tree[Tree*] --> wood[Wood]
        stone[Stone*] --> stoneFurnace[Stone Furnce]
        burnerMiningDrill[Burner Mining Drill] -->|Extraction| stone
        wood --> woodenGear[Wooden Gear]
        wood & woodenGear & stoneFurnace  --> burnerMiningDrill
        wood & woodenGear & stoneFurnace  --> burnerFarmingTower
        woodenGear & stoneFurnace & woodenPipe --> burnerPump
        wood --> woodenMixingBowl[Wooden Mixing Bowl]
        tree --> treeSeed[Tree Seed]
        treeSeed --> tree
        burnerFarmingTower -->|Extraction| tree
        wheat --> flour[Flour]
        wood --> woodenPipe[Wooden Pipe] & woodenUndergroundPipe[Wooden Underground Pipe]
        flour & water --> dough[Dough]
        woodenMixingBowl -->|Machine| dough
        dough --> bread[Bread]
        stoneFurnace -->|Machine| bread
        bread --> science1[Science 1]
    end
    science1 --> science1Tech
    subgraph science1Tech[Science 1 Tech]
        subgraph berryFarming[Berry Farming]
            bushFarm[Bush Farm] -->|Machine| blueberry[Blueberry] & blackberry[Blackberry] & raspberry[Raspberry]
            blueberry --> blueberryJam[Blueberry Jam] --> blueberryJamBread[Blueberry Jam Bread]
            blackberry --> blackberryJam[Blackberry Jam] --> blackberryJamBread[Blackberry Jam Bread]
            raspberry --> raspberryJam[Raspberry Jam] --> raspberryJamBread[Raspberry Jam Bread]
            burnerPress[Burner Press] -->|Machine| blueberryJam & blackberryJam & raspberryJam
            blueberryJamBread & blackberryJamBread & raspberryJamBread --> copperOre[Copper Ore]
        end
        subgraph vegetables1[Vegetables 1]
            carrot[Carrot] & lettuce[Lettuce] & onion[Onions] & cucumber[Cucumber] & pepper[Pepper] & tomato[Tomato] --> vegetableSalad[Vegetable Salad]
            %%tomato --> tomatoSeeds[Tomato Seeds]
            %%tomatoSeeds --> tomato
            %%carrot --> tomatoSeeds[Tomato Seeds]
            %%carrotRoot --> carrot
            %%tomato --> tomatoSeeds[Tomato Seeds]
            %%tomatoSeeds --> tomato
            vegetableSalad --> clay[Clay]
            
        end
        subgraph flowers1[Flowers 1]
            sunflower[Sunflower] --> sunflowerSeeds[Sunflower Seeds]
        end
        subgraph basicSmelting[Basic Smelting]
            clay --> ceramic[Ceramic] --> ceramicOven[Ceramic Oven]
            copperOre --> copper[Copper]
            ceramicOven -->|Machine| copper
        end
        subgraph basicElectronics[Basic Electronics]
            copper --> copperWire[Copper Wire]
            copperWire & ceramic --> basicCircuitBoard[Basic Circuit Board]
            basicCircuitBoard --> inserter[Inserter]
        end
        vegetables1 & berryFarming --> basicSmelting
        flowers1 & basicSmelting --> basicElectronics
    end

```