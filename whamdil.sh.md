# whamdil.sh

```Bash
# Path to directories
REF=/home/flaudanum/DEV/Projects/whamdil/dev/tests/test_cases/path01
COMP=/home/flaudanum/DEV/Projects/whamdil/dev/tests/test_cases/path02

# Misnaming $REF/Path_A/Path_AB/Path_ABA/file_02
mv $COMP/Path_A/Path_AB/Path_ABA/file_02C $COMP/Path_A/Path_AB/Path_ABA/file_02

# Misplaced copies of [REF]/file_07
mv $COMP/Path_A/Path_AA/file_07C $COMP/file_07
rm -i $COMP/Path_A/Path_AB/Path_ABA/file_07

# Misplaced copies of [REF]/file_08
mv $COMP/Path_A/Path_AB/Path_ABA/file_08 $COMP/file_08

# Misplaced copies of [REF]/Path_A/Path_AA/file_01
mv $COMP/Path_B/file_01 $COMP/Path_A/Path_AA/file_01

# Misplaced copies of [REF]/Path_A/Path_AB/Path_ABA/file_02
mv $COMP/file_02CC $COMP/Path_A/Path_AB/Path_ABA/file_02

# Misplaced copies of [REF]/Path_B/file_01
mv $COMP/Path_A/Path_AA/file_01 $COMP/Path_B/file_01

# Missing file $REF/Path_B/file_06 in $COMP
cp $REF/Path_B/file_06 $COMP/Path_B/file_06

# New file $COMP/file_10
cp $COMP/file_10 $REF/file_10

# New file $COMP/Path_A/file_09
cp $COMP/Path_A/file_09 $REF/Path_A/file_09

# Redundancy: manual operation must be considered
```