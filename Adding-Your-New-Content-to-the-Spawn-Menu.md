Here's an example of what I use.
```lua
require("mount")

-- Fistful of Frags
do
	local files, dirs = file.Find("*", "fof")
	if #files == 0 and #dirs == 0 then
		if mount.Mount("../Fistful of Frags/fof", "fof", 265630, PATH_ADD_TO_TAIL) ~= FILESYSTEM_MOUNT_OK then
			print("Error mounting fistful of frags folder")
		end
		if mount.Mount("../Fistful of Frags/fof/fof_dir.vpk", "fof", 265630, PATH_ADD_TO_TAIL) ~= FILESYSTEM_MOUNT_OK then
			print("Error mounting fistful of frags vpk")
		end
	end
end

-- The Stanley Parable
do
	local files, dirs = file.Find("*", "thestanleyparable")
	if #files == 0 and #dirs == 0 then
		if mount.Mount("../The Stanley Parable/thestanleyparable", "thestanleyparable", 221910, PATH_ADD_TO_TAIL) ~= FILESYSTEM_MOUNT_OK then
			print("Erorr mounting the stanley parable folder")
		end
	end
end

-- Spawnlists
local function RecursiveFindModels(dir, pathid, out)
	local files, dirs = file.Find(dir.."/*", pathid)

	for _, subdir in pairs(dirs) do
		RecursiveFindModels(dir.."/"..subdir, pathid, out)
	end

	for _, f in pairs(files) do
		if string.sub(f, -4) == ".mdl" then
			out[#out + 1] = {type = "model", model = dir .. "/" .. f}
		end
	end
end

hook.Add("PopulatePropMenu", "Zerf_MountedGames_Spawnlists", function()
	local id_fof = 8901
	local id_stanley = 8902

	local id_parent = 0

	local spawnlist_fof = {{type = "header", text = "Props"}}
	RecursiveFindModels("models", "fof", spawnlist_fof)
	spawnmenu.AddPropCategory("settings/spawnlist/spawnlist_fof.txt", "Fistful of Frags", spawnlist_fof, "icon16/box.png", id_fof, id_parent)

	local spawnlist_stanley = {{type = "header", text = "Props"}}
	RecursiveFindModels("models", "thestanleyparable", spawnlist_stanley)
	spawnmenu.AddPropCategory("settings/spawnlist/spawnlist_stanley.txt", "The Stanley Parable", spawnlist_stanley, "icon16/box.png", id_stanley, id_parent)
end)

-- I have no idea why I made this
hook.Add("PostGamemodeLoaded", "Zerf_RemoveSpawnlistHookIfNotSandbox", function()
	if not GAMEMODE.IsSandboxDerived then
		hook.Remove("PopulatePropMenu", "Zerf_MountedGames_Spawnlists")
	end
	hook.Remove("PostGamemodeLoaded", "Zerf_RemoveSpawnlistHookIfNotSandbox")
end)
```