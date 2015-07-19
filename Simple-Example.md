VelocityComponent and PositionComponent.

    public class VelocityComponent
    {
        public var x:Number;
        public var y:Number;
        
        public function VelocityComponent(x:Number, y:Number)
        {
            this.x = x;
            this.y = y;
        }
    }
    
    public class PositionComponent
    {
        public var x:Number;
        public var y:Number;
        
        public function PositionComponent(x:Number, y:Number)
        {
            this.x = x;
            this.y = y;
        }
    }

Update entity position by velocity with MovementSystem

    public class MovementSystem extends EntitySystem 
    {
    
        override public function tick(time:Number):void
        {
            var entities:IEntities = this.getEntities(VelocityComponent, PositionComponent);
            for(entities.begin(); !entities.end(); entities.next())
            {
                var entity:IEntity = entities.current;
                entity.get(PositionComponent).x += entity.get(VelocityComponent).x * time;
                entity.get(PositionComponent).y += entity.get(VelocityComponent).y * time;
            }
        }
    }

Or with EntityProcessingSystem

    public class MovementSystem extends EntityProcessingSystem 
    {
        
        override protected function initialize():void
        {
            this.setProcessingEntities(VelocityComponent, PositionComponent);
        }
        
        override public function processEntity(entity:IEntity):void
        {
            entity.get(PositionComponent).x += entity.get(VelocityComponent).x * this.time;
            entity.get(PositionComponent).y += entity.get(VelocityComponent).y * this.time;
        }
    }

Usage (Main class of the application):

    public  class Application extends Sprite
    {    
    
        private var _entity:IEntity;
        
        public function Application()
        {
            this.addEventListener(Event.ADD_TO_STAGE, this.addToStageHandler);
            super();
        }
        
        private function addToStageHandler(event:Event):void
        {
            this.removeEventListener(Event.ADD_TO_STAGE, this.addToStageHandler);
            //Initialize Gimmick
            Gimmick.addSystem(MovementSystem);
            Gimmick.addToScope(MovementSystem);
            //Create new entity
            _entity = Gimmick.createEntity("Some entity");
            _entity.add(new VelocityComponent(2, 4));
            _entity.add(new PositionComponent(0, 0));
            //start game loop
            this.stage.addEventListener(Event.ENTER_FRAME, this.enterFrameHandler);
        }
        
        private function enterFrameHandler(event:Event):void
        { 
            //Update Gimmick, update all in scope systems
            Gimmick.tick();
            //Will trace new position of entity 
            trace(_entity.get(PositionComponent).x, _entity.get(PositionComponent).y);
        }
        
    }

More Examples you can found in [Gimmick-Examples](https://github.com/MerlinDS/Gimmick-Examples)