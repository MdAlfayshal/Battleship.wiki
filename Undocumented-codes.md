These codes should have been documented
* Ship.vb
* Player.vb
1. <summary> To assign the names to newly created ships. </summary> <value>The <c> game controller</c></value> 

    Public Sub New(ByVal controller As BattleShipsGame) 
      _game = controller 
      for each ship add the ships name so the seagrid knows about them 
      for Each name As ShipName In [Enum].GetValues(GetType(ShipName)) 
          If name <> ShipName.None Then 
               _Ships.Add(name, New Ship(name)) 
          End If 
      Next 
        RandomizeDeployment() 
    End Sub 
2. <summary> Setting of ReadOnly Property that returns the length's value of a ship deducted 1 </summary> 
    Public ReadOnly Property IsDestroyed() As Boolean 
        Get
          check if all ships are destroyed... -1 for the none ship
          Return _playerGrid.SHipsKilled = [Enum].GetValues(getType(ShipName)).Length - 1
         End Get
    End Property
 
