Angular ptojet

npm install -g @angular/cli

ng new CodeingHub.UI--no-strict --standalone false --routing false

ng g c component-name
ng g s service-name
ng g d directive-name
ng serve
ng serve -o

Material UI

ng add @angular/material

import { MatSlideToggleModule } from '@angular/material/slide-toggle';

@NgModule ({
  imports: [
    MatSlideToggleModule,
  ]
})
class AppModule {}

<mat-slide-toggle>Toggle me!</mat-slide-toggle>

.NET 6

dotnet new webapi -n api