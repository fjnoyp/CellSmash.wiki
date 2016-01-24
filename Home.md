Welcome to the Celldom wiki!

### Raw game url : https://rawgit.com/fjnoyp/CellSmash/master/index.html

# Basic Game Overview 

In Celldom you control a group of cells in a dangerous cell eat cell world.  You move a avatar cell which the other cells flock towards.  Movement is done with WASD.  Your cells can move into different formations with the qert keys.  

Other cells seek to expand and grow as well and follow different strategies to that end.  Strategic movement and tactical use of formations will help you overcome and dominate the Celldom.  

# Basic Code Overview 

All living cells in the game are an instance of entity.js.  entity_mixins.js specifies unique behaviors such as infect, move, walker, and more that control different aspects of cell behavior.  Cells are differentiated by color, symbol, moveStrategy, parentCell, and targetEntity.  moveStrategy determines how cells interact with the world.  parentCells are for cells which follow other avatar cells and move and fight together with their fellow sibling cells.  

# Creating New Creatures 

Creature behavior is solely determined by move strategy.  Game.CellMoveStrategies is a global object that stores all move behaviors.  All attached objects return moveDeltas which are objects with an x and y attribute that specifies what offset the cell should take.  Adding new behaviors is easy, here is an example of one: 


      "RandomSweep": {
            getMoveDeltas: function () {
            if (!this.targetPos) {
                this.targetPos = this.getMap().getRandomWalkableLocation();
            }

            var deltas;
            if (Math.random() < 0.8) {
                deltas = Game.CellMoveStrategies._moveToward(
                    this.getPos(),
                    this.targetPos);
            }
            else {
                deltas = Game.CellMoveStrategies._circleAround(
                    this.getX(),
                    this.getY(),
                    this.targetPos);
            }

            if ((deltas.x === 0 && deltas.y === 0) || Math.random() < 0.01) {
                this.targetPos = null;
            }

            return deltas;
        }
    }

Afterwards, call setMoveStrategy on the created cell instance.  