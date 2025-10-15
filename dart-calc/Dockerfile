FROM dart:stable AS build

WORKDIR /calcdart

COPY . .
RUN dart compile exe calc.dart -o calc

CMD ["/calcdart/calc"]
