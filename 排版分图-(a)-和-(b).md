```latex
\begin{figure}[htbp]
    \centering
    \begin{subfigure}[b]{0.45\textwidth}
        \centering
        \includegraphics[width=\textwidth]{example-image-a}
        \caption{分图A} % 自动在下方居中显示 (a) 分图A
    \end{subfigure}
    \hfill
    \begin{subfigure}[b]{0.45\textwidth}
        \centering
        \includegraphics[width=\textwidth]{example-image-b}
        \caption{分图B} % 自动在下方居中显示 (b) 分图B
    \end{subfigure}
    \caption{总图名}
\end{figure}
```