```python
import os
import copy
from abc import ABC, abstractmethod
from typing import Optional, Dict

from modular_extractor.core import file
from modular_extractor.tools.text_processing import text_without_tables

class BaseExtractor(ABC):
    """
    Abstract base class for all text extractors.
    All concrete extractors must implement the `_run_impl` method.
    """

    def __init__(self) -> None:
        if not isinstance(self, BaseExtractor):
            raise TypeError(f"Expected extractor to be an instance of BaseExtractor, got {type(self).__name__} instead.")


    def run(self, file: "file.File") -> None:
        before = copy.deepcopy(file.pages)

        self._run_impl(file)

        if before == file.pages:
            raise RuntimeError("You have to modify 'file.pages' in your extractor.")


    @abstractmethod
    def _run_impl(self, file: "file.File") -> None:
        """
        Run the extraction process and update the file.pages attribute.

        Args:
            file (File): The File object to update.
        """
        pass


class DoclingExtractor(BaseExtractor):
    def __init__(self):
        super().__init__()
        try:
            from docling.document_converter import DocumentConverter
        except ImportError:
            raise ImportError("'docling' is not installed. Run `pip install docling`")
        try:
            import pandas as pd
        except ImportError:
            raise ImportError("'pandas' is not installed. Run `pip install pandas`")

        self.doc_converter = DocumentConverter()
        self.conv_res = doc_converter.convert(file.path)
        
    @property
    def text(self):
        page_text = self.conv_res.document.export_to_text()
        file.pages[0]["text"] = page_text

    @property
    def markdown(self):
        page_md = self.conv_res.document.export_to_markdown()
        file.pages[0]["text_md"] = page_md
            
    @property
    def tables(self):
        for table in self.conv_res.document.tables:
            table_df: pd.DataFrame = table.export_to_dataframe()
            file.pages[0]["tables"].append(table_df)


```