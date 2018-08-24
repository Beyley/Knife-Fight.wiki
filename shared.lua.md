This will be an explanation of each piece of code in the file shared.lua

(


`GM.Name = "Knife Fight"`

`GM.Author = "Ep1c_M1n10n"`

`GM.Email = "ep1cm1n10n123@gmail.com"`

`GM.Website = "ep1cm1n10n.ddns.net"`

) This piece of code is not usually seen but shows the website, name, author and stuff like that.

(


`models = {"models/player/kleiner.mdl", "models/player/police.mdl", "models/player/police_fem.mdl", `

`"models/player/combine_soldier.mdl", "models/player/combine_super_soldier.mdl", `

`"models/player/combine_soldier_prisonguard.mdl", "models/player/Group01/male_07.mdl"}`

`maps = {"gm_construct", "gm_flatgrass"}`

`knifes = {"csgo_flip", "csgo_default_knife", "csgo_bayonet", "csgo_default_t", "csgo_bowie"}`

`startTime = os.time()`

`endTime = startTime+3000`

`currentMap = game.GetMap()`

`isloaddone = 0`

) This sets some variables and tables for later use

(

`function GM:Initialize()`

`end`

) Not used by my code

(

`function GM:Tick()`

	`//RunConsoleCommand( "give", table.Random(knifes) )`

`if os.time() >= endTime then`

	`game.ConsoleCommand("changelevel " ..table.Random(maps).. "\n")`

end

end

) This is a function that runs every tick, what this currently does is it checks when it will change maps.

(

    `function sql_value_stats ( ply )`

	`unique_id = sql.QueryValue("SELECT unique_id FROM player_info WHERE unique_id = '"..steamID.."'")`

	`kills = sql.QueryValue("SELECT kills FROM player_info WHERE unique_id = '"..steamID.."'")`

	`gitkills = sql.QueryValue("SELECT kills FROM player_info WHERE unique_id = '"..steamID.."'")`

	`ply:SetNWString("unique_id", unique_id)`

	`ply:SetNWInt("kills", kills)`

`end`

) This grabs data from a sql database file like kills, steamID and other things

(

`function saveStat ( ply )`

	`kills=ply:GetNWInt("killcounter")`

	`print(ply:GetNWInt("killcounter"))`

	`print(kills)`

	`unique_id = ply:GetNWString ("SteamID")`

	`print(unique_id)`

	`print(ply:GetNWString ("SteamID"))`

	`sql.Query("UPDATE player_info SET kills = "..kills.." WHERE unique_id = "..unique_id.."")`

	`print("Stats updated !")`

`end`

) Currently filled with debug stuff but it saves stuff like kills (not working), and deaths (planned), and steamID

(

function tables_exist()

 
	if (sql.TableExists("player_info")) then

		Msg("The table already exists!")

	else


		if (!sql.TableExists("player_info")) then

			query = "CREATE TABLE player_info ( unique_id varchar(255), kills int, deaths int )"

			result = sql.Query(query)

			if (sql.TableExists("player_info")) then

				Msg("Success ! table 1 created \n")

			else

				Msg("Somthing went wrong with the player_info query ! \n")

				Msg( sql.LastError( result ) .. "\n" )

			end	

		end

		end

	end

) This checks to see if the tables are there in a DB file

(


`function new_player( SteamID, ply )`

 

		`steamID = SteamID`

		`sql.Query( "INSERT INTO player_info (`unique_id`, `kills`)VALUES ('"..steamID.."', '0')" )`

		`result = sql.Query( "SELECT unique_id, kills FROM player_info WHERE unique_id = '"..steamID.."'" )`

		`if (result) then`

 

		`else`

			`Msg("Something went wrong with creating a players info !\n")`

		`end`

`end`

)

(


`function player_exists( ply )`

 

	`steamID = ply:GetNWString("SteamID")`

 

	`result = sql.Query("SELECT unique_id, kills FROM player_info WHERE unique_id = '"..steamID.."'")`

	`if (result) then`

			`sql_value_stats( ply ) // retrieve the stats`

	`else`

		`new_player( steamID, ply ) // Create a new player `

	`end`

`end`

) This collects the data of an existing player in a DB file

(


`function Initialize()`

	`tables_exist()`

`end`

) Runs the table check when the gamemode initalizes