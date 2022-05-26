A continuación se muestra un ejemplo de un archivo \texttt{Dockerfile}:

\begin{lstlisting}
  FROM mcr.microsoft.com/dotnet/runtime:3.1 AS base
  WORKDIR /app
  
  FROM mcr.microsoft.com/dotnet/sdk:3.1 AS build
  WORKDIR /src
  COPY ["MMOTFG_Bot/MMOTFG_Bot.csproj", "MMOTFG_Bot/"]
  RUN dotnet restore "MMOTFG_Bot/MMOTFG_Bot.csproj"
  COPY . .
  WORKDIR "/src/MMOTFG_Bot"
  RUN dotnet build "MMOTFG_Bot.csproj" -c Release -o /app/build
  
  FROM build AS publish
  RUN dotnet publish "MMOTFG_Bot.csproj" -c Release -o /app/publish
  
  FROM base AS final
  WORKDIR /app
  COPY --from=publish /app/publish .
  COPY ./MMOTFG_Bot/assets ./assets
  ENTRYPOINT ["dotnet", "MMOTFG_Bot.dll"]
\end{lstlisting}

Cada una de las órdenes especificadas en las líneas del \texttt{Dockerfile} se van ejecutando en orden. La palabra \texttt{FROM} indica que se va a usar una imagen alojada en un registro, y \texttt{AS} indica el nombre con el que va a ser referida a partir de ese momento. \smallskip

\texttt{WORKDIR} establece el directorio de trabajo por defecto que se utilizará dentro del sistema de archivos de la imagen que se está generando. \smallskip

\texttt{RUN} indica que se va a ejecutar un comando en la máquina que está generando la imagen. En este caso, ese comando compila el proyecto del framework en la carpeta \texttt{app/publish} de la imagen. \smallskip

\texttt{COPY} copia archivos desde una ruta local de la máquina huésped hacia una carpeta dentro de la imagen. En este caso, se están copiando los assets que se emplearán en el juego. \smallskip

Finalmente, \texttt{ENTRYPOINT} establece la primera opción que se realizará al ejecutar un contenedor basado en la imagen que se ha generado. En este caso, se ejecutará el comando \texttt{dotnet} sobre el archivo \texttt{MMOTFGBot.dll}, que iniciará la ejecución del programa compilado.\smallskip