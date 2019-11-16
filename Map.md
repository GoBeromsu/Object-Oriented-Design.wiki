static final private Map map = new Map();
static private ArrayList<Tile> tiles;
private Map() // tiles에 타일 값들을 채워넣는다.

static Map getInstance()
static ArrayList<Monster> getMonstersAt(TileType pos)
ArrayList<Tile> getTiles()
addMonstersAt(TileType pos, Monster monster)
void setMonstersAt(TileType pos, ArrayList<Monster> monsters)
