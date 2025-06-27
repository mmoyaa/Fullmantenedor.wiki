<div class="container">
  <div class="row">
    <div class="col-md-4"> </div>
    <div class="col-md-4">
      <strong>N° De Concesión</strong> {{this.general.ccmmmActual.numconcesion}} <br>
      <strong>Rut Usuario</strong> {{this.general.usuarioConectado.rut}}
    </div>


  </div>
  <form [formGroup]="formmov" id="formmov" name="formmov" name="formmov">
    <br><br>
    <div class="row">
     
      <div class="col-md-4 col-sm-12  col-6 ">
        <label>Tipo Movimiento </label>

        <select class="form-select " aria-label="Large select example" formControlName="Tmovimientos">
          <option *ngFor="let x of tiposTramite" [value]="x.CDTPTramite">{{x.GLTPTramite}}</option>
        </select>

        <div class="col-sm-9">
          <div class="alert alert-danger mb-2 alerta" *ngIf="formmov.get('Tmovimientos')?.invalid">
            <span>{{'Seleccione un tipo de Movimiento ' }}</span>
          </div>
        </div>
      </div>
        <div class="col-md-2 col-sm-12  col-6">

        <label>Fecha Decreto/Resolución. </label>

        <input type="date" name="" id="" class="form-control" formControlName="FcDecreto" >
      </div>
      <div class="col-md-2 col-sm-12  col-6  ">

        <label>Decreto/Resolución. </label>
        <select [formControl]="tipoControl" aria-label="Large select example" (change)="onTipoSeleccionado()"
          class="form-control ">
       
          <option aria-label="Large select example" class="form-control " value="NrDecreto" [selected]="1" >N° Decreto</option>
          <option aria-label="Large select example" class="form-control " value="NrResolucion">N° Resolución</option>
        </select>


      </div>

      <div class="col-md-2 col-sm-12  col-6  ">
        <br>
        <div *ngIf="tipoControl.value === 'NrDecreto'">
          <input type="text" formControlName="NrDecreto" class="form-control " placeholder="Ingrese N° Decreto" (keypress)="permitirSoloNumeros($event)" />
        </div>
        <div *ngIf="tipoControl.value === 'NrResolucion'">
          <input type="text" formControlName="NrResolucion" class="form-control " placeholder="Ingrese N° Resolución" (keypress)="permitirSoloNumeros($event)" />
        </div>
      </div>

   
      <div class="col-md-1 col-sm-12  col-6 "></div>

    </div>
    <br>
    <div class="row ">

      <div class="col-md-3 col-sm-12  col-6 "></div>
      <div class="col-md-1 col-sm-12  col-6 "></div>
    
      <div class="row">
 
        <div class="col-md-3 col-sm-3  col-6">
          <p> Carta Shoa</p>

          <select class="form-select form-select-sm mb-3" aria-label="Large select example" formControlName="cartashoa">
            <option>Seleccione...</option>
            <option *ngFor="let x of tiposCartaShoa" [value]="x.IDCarta">{{x.Glcarta}}</option>
          </select>

        </div>
        <div class="col-md-2 col-sm-3  col-6">
          <p>Datum </p>

          <select class="form-select form-select-sm mb-3" aria-label="Large select example" formControlName="datum">
            <option>Seleccione...</option>
            <option *ngFor="let x of tiposDatum" [value]="x.CDTPDatum">{{x.GLTPDatum}}</option>
          </select>

        </div>
        <div class="col-md-2 col-sm-12 col-6">
          <p>Indicador </p>

          <select class="form-select " aria-label="Large select example" formControlName="movincluido1">
            <option *ngFor="let x of indicadores" [value]="x.CDTPIndicador">{{x.GLTPIndicador}}</option>
          </select>

          <div class="col-sm-9">
            <div class="alert alert-danger mb-2 alerta" *ngIf="formmov.get('movincluido1')?.invalid">
              <span>{{ 'Seleccione el tipo de Indicador '}}</span>
            </div>
          </div>
        </div>

      </div>
      <br>
      <div class="row">

      
        <span class="espacio"> Libro Matriz</span>
        
        <div class="col-md-1 col-sm-12  col-4 elfondo esquinaiz">

          <p>Ins. Página </p>

          <div><input class="form-control form-control-sm" type="text" placeholder=""
              aria-label=".form-control-sm example" formControlName="InsPagina"  (keypress)="permitirSoloNumeros($event)"></div>

          <div class="alert alert-danger mb-2 alerta" *ngIf="formmov.get('InsPagina')?.invalid">
            <span>{{ mensajeError('InsPagina') }}</span>
          </div>
        </div>
        <div class="col-md-1 col-sm-12  col-4 elfondo ">
          <p>Ins. Columna </p>

          <div><input class="form-control form-control-sm" type="text" placeholder=""
              aria-label=".form-control-sm example" formControlName="inscolumna" (keypress)="permitirSoloNumeros($event)"> </div>


          <div class="alert alert-danger mb-2 alerta" *ngIf="formmov.get('inscolumna')?.invalid">
            <span>{{ mensajeError('inscolumna') }}</span>
          </div>
        </div>
        <div class="col-md-1 col-sm-12  col-4 elfondo esquinaDerech ">
          <p>Ins. Línea </p>

          <div><input class="form-control form-control-sm " type="text" placeholder=""
              aria-label=".form-control-sm example" formControlName="insLinea" (keypress)="permitirSoloNumeros($event)"></div>

          <div class="alert alert-danger mb-2 alerta" *ngIf="formmov.get('insLinea')?.invalid">
            <span>{{ mensajeError('insLinea') }}</span>
          </div>
        </div>
        <div class="col-md-4 col-sm-12  col-6 ">
          
          <textarea class="form-control" formControlName="descripcion" maxlength="500" rows="4.9" cols="195"
            placeholder="Breve Descripción ">
              </textarea>
          <!-- <div class="col-sm-5">
            <span *ngIf="formmov.get('descripcion')?.invalid" class="alert alert-danger alerta"> Breve Descripción 
            </span>
          </div> -->

            <div>
          <p class="contadorNumeros" [ngStyle]="{
                color: (formmov.get('descripcion')?.value?.length || 0) > 450 ? 'red' : 'black'
              }">
            {{ formmov.get('descripcion')?.value?.length || 0 }}/500 caracteres
          </p>
          </div>
        </div>
      </div>

    </div>


    <br>
    <div class="row">
     
       
        <div class="col-3">
          <label>
            <input type="radio" name="opcion1" value="no" (change)="onRadioChange1('no')" checked> No
          </label>
          <label>
            <input type="radio" name="opcion1" value="si" (change)="onRadioChange1('si')"> Sí
          </label>

          <div class="form-group">
            <label>Fecha Escritura / Publicación Diario Oficial</label>
            <input type="date" formControlName="FcEscritura" id="fecha1" class="form-control" [disabled]="isDisabled1">
          </div>
        </div>


        <div class="col-3">
          <div>
            <label>
              <input type="radio" name="opcion2" value="no" (change)="onRadioChange2('no')" checked> No
            </label>
            <label>
              <input type="radio" name="opcion2" value="si" (change)="onRadioChange2('si')"> Sí
            </label>
            <div class="form-group">
              <label>Fecha De Vigencia</label>
              <input type="date" formControlName="FcVigencia" id="fecha2" class="form-control" [disabled]="isDisabled2">
            </div>
          </div>
        </div>
        <div class="col-3">
          <div>
            <label>
              <input type="radio" name="opcion3" value="no" (change)="onRadioChange3('no')" checked> No
            </label>
            <label>
              <input type="radio" name="opcion3" value="si" (change)="onRadioChange3('si')"> Sí
            </label>
            <div class="form-group">
              <label>Fecha Acta de Entrega</label>
              <input type="date" formControlName="FcEntrega" id="fecha3" class="form-control" [disabled]="isDisabled3">
            </div>
          </div>
        </div>
      
    </div>
    <div class="row">
      <div class="col-md-1 col-sm-12  col-6  "></div>


    </div>
    <br>
    <div class="row ">
      <div class="col-md-1 col-sm-12  col-6  ">

        <!-- <input type="text" name="" id="" class="form-control" formControlName="idConcesion">
        <input type="text" name="" id="" class="form-control" formControlName="nrusuario"> -->
      </div>


    </div>
    <br>
    <br>
    <div class="row">
      <div class="col-md-1 col-sm-12  col-6  ">

      </div>

      <div class="col-md-1 col-sm-12  col-6 ">
        <button type="submit" [disabled]="!formmov.valid" class="btn btn-primary btn-guardar"
          (click)="guardarMovimiento()">Guardar</button>


      </div>

      <div class="col-md-1 col-sm-12  col-6 ">
        <button class="btn btn-danger" type="reset">Limpiar</button>
      </div>
    </div>
  </form>















  <!-- <div class="form-check">
    <label class="form-check-label">
      <input class="form-check-input" type="radio" formControlName="movincluido1" value="VIPC">
      Mov. Incluido Reajuste V.IPC / P.Oro
    </label>
  </div> -->

  <!-- <div class="form-check">
    <label class="form-check-label">
      <input class="form-check-input" type="radio" formControlName="movincluido1" value="UTM">
      Mov. Incluido Reajuste U.T.M.
    </label>
  </div> -->


  <!-- <button type="submit" [disabled]="!formmov.valid" class="btn btn-primary btn-guardar"
              (click)="onSubmit($event)" (click)="guardarMovimiento()">Guardar</button> -->