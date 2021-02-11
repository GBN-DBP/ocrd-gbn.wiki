As principais ferramentas do OCR-D podem ser instaladas da seguinte maneira:

- `conda activate ocrd` ativa o env `ocrd`, aonde os módulos serão instalados
- `conda install -c conda-forge parallel` instala o GNU parallel, que é uma dependência da build que não está instalada na constantine
- `git clone https://github.com/OCR-D/ocrd_all` clona o (meta-)repositório do OCR-D que aponta para os principais projetos
- `cd ocrd_all` vai para o diretório do repo recém-clonado
- `make all DISABLED_MODULES='cor-asv-fst opencv-python ocrd_kraken clstm ocrd_ocropy tesseract tesserocr ocrd_tesserocr ocrd_olena'` instala todos os módulos exceto os da lista especificada. Os cinco primeiros desta lista são módulos desabilitados por padrão no ocrd_all, enquanto os quatro últimos estamos deixando de lado por enquanto pois possuem dependências que não estão instaladas na constantine e tampouco podem ser instaladas pelo conda.