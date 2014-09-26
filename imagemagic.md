for f in *.png;do convert $f -fx '0.3*r+0.6*g+0.1*b' "t/"${f/.png/}"_DISABLE.png";done
convert -crop 100%x50% +repage block.png %d.png